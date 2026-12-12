# Hardware Image Filters on an FPGA: Gaussian Blur, Sharpen, Grayscale and Sobel Edge Detection

**ECE 287 Final Project** · Joshua Pena · Terasic DE1-SoC (Intel Cyclone V)

A hardware image processing engine that applies 3×3 convolution filters to a picture stored in on chip memory and shows the result on a VGA monitor. Flipping a switch recomputes all 19,200 pixels in under 15 ms, faster than one screen refresh, with no processor and no software involved.

> 🎥 **Demo video:** [YouTube: Hardware Image Filters on the DE1-SoC](https://www.youtube.com/watch?v=YOUR_VIDEO_ID)

![All five filters plus split screen, from simulation of the hardware](https://raw.githubusercontent.com/Pluse03/FPGAImageFilters/main/docs/images/filters.png)
*Output of the hardware design (exact simulation) on a test scene: each filter, plus split screen.*

---

## Contents
1. [Problem description](#1-problem-description)
2. [Background](#2-background)
3. [Design](#3-design)
   - [3.1 System overview](#31-system-overview)
   - [3.2 How the image is stored](#32-how-the-image-is-stored)
   - [3.3 The filter engine](#33-the-filter-engine)
   - [3.4 Display modes: split screen and side by side](#34-display-modes-split-screen-and-side-by-side)
   - [3.5 Switch inputs: synchronizer and debounce](#35-switch-inputs-synchronizer-and-debounce)
   - [3.6 How to use and extend the project](#36-how-to-use-and-extend-the-project)
4. [Results](#4-results)
5. [Problems found and fixed](#5-problems-found-and-fixed)
6. [Conclusion](#6-conclusion)
7. [Citations and borrowed work](#7-citations-and-borrowed-work)

---

## 1. Problem description

Image filters such as blur, sharpen and edge detection are used everywhere, such as photo editing, video processing, and as the first stage of computer vision and image recognition systems. They all rely on the same operation, **convolution**. Every output pixel is a weighted sum of a small neighborhood of input pixels.

In software a CPU computes this one instruction at a time. Graphics processors and image processing chips instead build the operation directly into hardware. The goal of this project was to do the same on an FPGA board:

- Store an image in the FPGA's on chip memory and display it on a VGA monitor.
- Build a hardware **filter engine** that applies a 3×3 **Gaussian blur** and recomputes the whole image whenever the user changes a setting.
- Extend the engine to more filters (**sharpen, grayscale, Sobel edge detection**) and to **split screen** and **side by side** views that compare the original and filtered images.
- Keep the design simple enough to fit the board and verify it thoroughly.

## 2. Background

### Convolution and kernels
A **kernel** is a small grid of weights. To filter an image the kernel is centered on each pixel. Each pixel in the 3×3 window is multiplied by the matching weight, and the nine products are added to give the new pixel value ([Kernel (image processing)](https://en.wikipedia.org/wiki/Kernel_(image_processing))). Changing the weights changes the effect:

| Filter | Kernel | Effect |
|---|---|---|
| Gaussian blur | `1 2 1 / 2 4 2 / 1 2 1`, then ÷16 | Weighted average of the neighborhood: smooths detail and noise |
| Sharpen | `0 -1 0 / -1 5 -1 / 0 -1 0` | Exaggerates differences between a pixel and its neighbors |
| Sobel Gx | `-1 0 1 / -2 0 2 / -1 0 1` | Brightness change from left to right (vertical edges) |
| Sobel Gy | `-1 -2 -1 / 0 0 0 / 1 2 1` | Brightness change from top to bottom (horizontal edges) |

**Gaussian blur.** The weights follow a bell curve so closer pixels count more. The 3×3 kernel used here comes from Pascal's triangle (the row `1 2 1` multiplied by itself gives `1 2 1 / 2 4 2 / 1 2 1`). The weights add up to 16 so dividing by 16 keeps the brightness the same. Every weight is a power of two which makes the kernel cheap in hardware.

**Sobel edge detection.** The Sobel operator approximates how quickly brightness changes in the x and y directions ([Sobel operator](https://en.wikipedia.org/wiki/Sobel_operator)). This design combines the two directions as |Gx| + |Gy|, a common approximation of the true gradient magnitude √(Gx² + Gy²) that needs no square root. Flat areas give 0 (black) and edges give large values (white).

**Grayscale** is not a convolution. Instead, each output pixel depends only on that pixel. Brightness is approximated as (R + 2G + B) / 4 with green weighted most because the eye is most sensitive to green.

### VGA and frame buffers
The VGA monitor runs at 640×480 and 60 Hz, drawing one pixel at a time from left to right and top to bottom ([VGA timing, MIT 6.111](https://web.mit.edu/6.111/www/labkit/vga.shtml)). A **frame buffer** is memory that holds the picture, and the VGA driver reads it in step with the screen, so changing the memory changes the image. A full 640×480 frame with 24 bit color needs about 7.4 Mbit, more than the ~4 Mbit of block memory on the Cyclone V, so this project stores a **160×120** image and draws each pixel as a 4×4 block.

## 3. Design

### 3.1 System overview

```mermaid
flowchart LR
    SW[Switches SW] --> SYNC[Synchronizer] --> DB[Debounce FSMs] -->|mode, split, side| ENG
    SRC[(source_image<br/>original picture)] -->|read 9 neighbors| ENG[blur_engine<br/>FSM + datapath]
    ENG -->|write 1 pixel| FB[(draw frame)]
    FB --> FD[vga_frame_driver<br/>double buffer + 4x scaling] --> VGA[VGA monitor<br/>640x480 @ 60 Hz]
    ENG --> LED[LEDR / HEX0 status]
```

| Block | File | Role | Source |
|---|---|---|---|
| Synchronizer | `gaussian_blur_vga.v` | Two flip flops per switch | New |
| Debounce | `debounce.v` | Ignores switch bounce. The output changes after 100 stable clocks | Course starter code, with fixes |
| Source image | `gaussian_blur_vga.v` (instance of `vga_frame`) | Unchanging copy of the original picture for the filter | New instance of starter memory |
| Filter engine | `blur_engine.v` | Reads each pixel's 3×3 window, computes the filter, writes the result | New |
| Frame driver + VGA driver | `vga_frame_driver.v`, `vga_driver.v` | VGA timing, double buffered frame buffer, 4× scaling | Course starter code, unchanged |
| Status display | `gaussian_blur_vga.v` | HEX0 shows the filter number and LEDs show done, mode, split and side | New |

**Controls**

| Input | Function |
|---|---|
| SW[2:0] | Filter: `000` original, `001` blur, `010` sharpen, `011` grayscale, `100` edges (`101` to `111` original) |
| SW9 | Split screen |
| SW8 | Side by side (takes priority over SW9) |
| KEY0 | Reset |
| HEX0 | Current filter number |
| LEDR0 | On when the filtered image is complete |
| LEDR[3:1], LEDR8, LEDR9 | Filter number, side by side on, split screen on |

### 3.2 How the image is stored

Each pixel is a 24 bit word, `{R[7:0], G[7:0], B[7:0]}`, in on chip block RAM (`vga_frame`, 32,768 × 24 bits). The image is stored **column by column**:

```
address = x * 120 + y        (x = 0..159, y = 0..119)
```

so the eight neighbors of a pixel are at fixed offsets from its address:

```
 -121   -1  +119        up left    up     up right
 -120    0  +120   =    left     center    right
 -119   +1  +121        down left  down   down right
```

The memory has a **one clock read delay**: the address is registered on a clock edge, and the data appears one clock later.

There are four copies of this memory:

| Memory | Holds |
|---|---|
| `source_image` | The original image, never written. Every filter reads from it. |
| `the_vga_draw_frame` | The current filtered image, written by the filter engine |
| `vga_memory0`, `vga_memory1` | The frame driver's double buffer: one is displayed while the other is refilled from the draw frame, then they swap each frame, which prevents tearing |

**Why a separate source image?** The memories have a single port, and the draw frame is already being read by the frame driver and written by the filter. The filter also needs the *original* neighbors. Reading back its own output would blur pixels that were already blurred.

Filters are **not precomputed and stored**. Only one filtered image exists at a time, and it is recomputed from `source_image` whenever a switch changes. Storing all five results would need five more memories, which do not fit.

### 3.3 The filter engine

`blur_engine.v` is a **controller + datapath** design. A state machine steps through the work, and the datapath (address generation, adders, clamping and an output multiplexer) does the calculations.

```mermaid
stateDiagram-v2
    [*] --> START
    START --> INIT
    INIT --> PIX_START: latch switch settings, x = y = 0
    PIX_START --> SET_ADDR: clear sums, choose 9 neighbors or center only
    SET_ADDR --> WAIT_READ: address of neighbor k
    WAIT_READ --> ACCUM: memory latency
    ACCUM --> NEXT_K: add neighbor with its weight
    NEXT_K --> SET_ADDR: more neighbors
    NEXT_K --> WRITE: k = 8, or center only
    WRITE --> NEXT_PIXEL: write result to draw frame
    NEXT_PIXEL --> PIX_START: next pixel
    NEXT_PIXEL --> DONE: last pixel (159, 119)
    DONE --> INIT: a switch changed
```

**For each pixel:**

1. **`PIX_START`:** clear the accumulators and decide whether the pixel needs its full 3×3 window (blur, sharpen, edges) or only its center (original, grayscale, border pixels, and the unfiltered half of the display modes).
2. **`SET_ADDR`:** a 9 way multiplexer selected by the neighbor index `k` (0 to 8) picks the neighbor's address: the center address plus one of the fixed offsets above.
3. **`WAIT_READ`:** wait one clock for the memory. Without this state the engine would add the *previous* neighbor's value. The testbench confirmed this fails on thousands of pixels.
4. **`ACCUM`:** add the neighbor into the sums with its weight. All weights are powers of two, so "multiplying" is a bit shift, which costs no logic: ×2 is `<< 1`, ×4 is `<< 2`, ×5 is `(<< 2) + 1×`.
5. **`NEXT_K`:** repeat for all 9 neighbors.
6. **`WRITE`:** finish the arithmetic and write one 24 bit pixel to the draw frame.

**Arithmetic details**

- **Negative weights without negative numbers:** sharpen and Sobel have negative weights. Instead of signed numbers, the engine adds the terms with positive weights and the terms with negative weights into separate totals and compares them at the end. Results below 0 become 0 and results above 255 become 255 (**clamping**).
- **Border pixels** (x = 0 or 159, y = 0 or 119) lack a full window, so they are copied unchanged for blur and sharpen and drawn black for edges.

**Excerpt: Gaussian blur weights in `ACCUM`** (`blur_engine.v`):
```verilog
else if (run_mode == MODE_BLUR)
begin
	case (k)
		4'd4: // center x4
		begin
			sum_r <= sum_r + (q_r << 2);
			sum_g <= sum_g + (q_g << 2);
			sum_b <= sum_b + (q_b << 2);
		end
		4'd1, 4'd3, 4'd5, 4'd7: // up, left, right, down x2
		begin
			sum_r <= sum_r + (q_r << 1);
			sum_g <= sum_g + (q_g << 1);
			sum_b <= sum_b + (q_b << 1);
		end
		default: // corners x1
		begin
			sum_r <= sum_r + q_r;
			sum_g <= sum_g + q_g;
			sum_b <= sum_b + q_b;
		end
	endcase
end
```

**Recomputing on a switch change.** In `INIT` the engine latches the switch settings (`run_mode`, `run_split`, `run_side`), so a whole frame always uses one setting even if a switch moves partway through. In `DONE` it compares the live switches against the latched settings and restarts if anything changed.

### 3.4 Display modes: split screen and side by side

Both modes are implemented in the filter engine by changing **which source pixel** each screen position shows and **whether it is filtered**. The filter arithmetic itself is unchanged.

![Split screen and side by side](https://raw.githubusercontent.com/Pluse03/FPGAImageFilters/main/docs/images/display_modes.png)

- **Split screen (SW9):** every frame pixel (x, y) shows source pixel (x, y) as usual. Pixels with x < 80 are copied unfiltered (`keep_original`), so the line between original and filtered runs through the middle of one full size image.
- **Side by side (SW8):** each half of the screen shows the whole image at half size (80×60), original on the left and filtered on the right, with black bars above and below. Frame pixel (x, y) in rows 30 to 89 takes source pixel (2·(x mod 80), 2·(y − 30)), i.e. every other source pixel. The source address `half_x·240 + row·2` is computed with shifts, using 240 = 256 − 16. The engine **reads** from this shrunk position but **writes** to the screen position, which is what produces the half size copy.

### 3.5 Switch inputs: synchronizer and debounce

```verilog
always @(posedge clk or negedge rst)
	if (rst == 1'b0) begin
		SW_sync1 <= 10'd0;
		SW_sync2 <= 10'd0;
	end else begin
		SW_sync1 <= SW;        // first flip flop may go metastable
		SW_sync2 <= SW_sync1;  // second gets a full clock cycle to settle
	end
```

The synchronized switches feed the starter code's debounce module, a small state machine per switch (`ZERO → MAYBE_ONE → ONE → MAYBE_ZERO → ZERO`) that only changes its output after the input has been stable for more than 100 clocks (2 µs). Three bugs in this module were fixed (see [Problems found and fixed](#5-problems-found-and-fixed)).

### 3.6 How to use and extend the project

**Build and run**
1. Open `gaussian_blur_vga.qpf` in Quartus Prime and compile. The top level entity is `gaussian_blur_vga`.
2. In the Programmer, click **Auto Detect**, attach `output_files/gaussian_blur_vga.sof` to the **5CSEMA5** device (not the HPS), and program.
3. Connect a VGA monitor, set all switches down, and press KEY0.

**Use your own image:** run `python scripts/make_mif.py your_picture.jpg` (requires Pillow). It resizes the picture to 160×120 and writes `image.mif` for Quartus and `sim/image.hex` for simulation, in the column by column order above. Then recompile.

**Add a new 3×3 filter** (for example emboss or a box blur):
1. Add a mode number in `blur_engine.v` (e.g. `MODE_EMBOSS = 3'd5`) and include it in the `PIX_START` condition that decides which modes need the full 3×3 window.
2. Add an `else if (run_mode == MODE_EMBOSS)` branch in `ACCUM` with a `case (k)` giving each neighbor's weight. Use separate positive and negative accumulators for negative weights.
3. Add an `else if` line in `WRITE` that turns the sums into the output pixel, with clamping if needed.
4. Add the same filter to `expected_full()` in `scripts/check_results.py` and a `run_mode(...)` line in `sim/tb_blur_engine.v`, then rerun the simulation. It should report PASS.

**Things to keep in mind**
- Each neighbor read costs 4 clocks and every pixel needs a write, so a 3×3 filter takes about 39 clocks per pixel. A 5×5 kernel would take about 2.8× longer.
- Block RAM is nearly full: the starter design uses 288 of 397 RAM blocks, and `source_image` adds about 96 more. An additional full size image buffer will not fit.
- Any new input that is not clocked by `CLOCK_50` (buttons, GPIO) should go through a synchronizer.

**Simulation**
```bash
cd sim
iverilog -o tb_blur tb_blur_engine.v ../blur_engine.v vga_frame_sim.v
vvp tb_blur
python ../scripts/check_results.py
```
`vga_frame_sim.v` is a behavioral model of the Quartus RAM with the same one clock read delay. It is for simulation only and must not be added to the Quartus project.

## 4. Results

The design runs on the DE1-SoC with all five filters, split screen and side by side working.

![Zoomed detail](https://raw.githubusercontent.com/Pluse03/FPGAImageFilters/main/docs/images/zoom_detail.png)
*Zoomed in detail of the checkerboard in the test scene: blur softens the edges, sharpen exaggerates them, and Sobel keeps only the edges.*

<!-- Add a photo of the monitor and board here:
![Running on the DE1-SoC](https://raw.githubusercontent.com/Pluse03/FPGAImageFilters/main/docs/images/board_photo.jpg) -->

### Speed
Measured in clock cycles in simulation, at the board's 50 MHz clock:

| Setting | Clock cycles | Time to recompute the image |
|---|---|---|
| Blur, sharpen or edges (full screen) | 731,009 | 14.6 ms |
| Split screen, filtered half | 432,705 | 8.7 ms |
| Side by side, filtered | 283,553 | 5.7 ms |
| Original or grayscale | 134,401 | 2.7 ms |
| *One VGA frame, for comparison* | *840,000* | *16.8 ms* |

Every setting finishes in less than one screen refresh, so changes appear immediately.

### Verification

| Test | What it checks | Result |
|---|---|---|
| `sim/tb_blur_engine.v` + `scripts/check_results.py` | All 19,200 pixels the engine writes, for every filter and display mode, against an independent Python model using the same integer arithmetic | **15 / 15 configurations match exactly** |
| `sim/tb_top.v` | The complete system: switches flipped on and off like a user, a full frame captured from the VGA output pins for each setting | **12 / 12 configurations match** |
| Fault injection | The memory wait state removed on purpose | Thousands of pixels fail, confirming the test catches timing errors |

The filter itself uses no multipliers or DSP blocks.

## 5. Problems found and fixed

**Switches stopped responding until reset.** On the board, the first filter selection worked, but later switch changes were ignored until KEY0 was pressed. Simulation showed no problem. The cause was metastability: the switches went straight into the debounce state machine, and a switch changing near a clock edge could leave the three state flip flops in an invalid code. The starter code sent invalid codes to an `ERROR` state whose next state was `ERROR`, so that switch froze. Forcing that state in simulation reproduced the board's behavior exactly. **Fix:** a two flip flop synchronizer on every switch, and invalid states now return to `START`, so the state machine can always recover.

**Switches could turn on but never off.** The debounce transition from `MAYBE_ZERO` went to `ONE` instead of `ZERO`. **Fix:** corrected the next state, and gave the debounce output a defined reset value (it was undefined for the first clocks after reset, exactly when the filter engine reads the mode).

**Wrong colors in dark pixels.** The original image conversion script printed colors with `%x`, which drops the leading zero of any value under 16 (e.g. `0a` became `a`), shifting the digits of about 1,200 of the 19,200 pixels. A blur would spread those errors into neighboring pixels. **Fix:** `scripts/make_mif.py` writes every color with `%02x`.

**Lesson learned:** some hardware bugs cannot appear in simulation, because a simulator never has an input change at exactly the wrong moment. Every asynchronous input needs a synchronizer, and every state machine needs a way out of invalid states.

## 6. Conclusion

This project built a hardware image processing engine on the DE1-SoC that applies Gaussian blur, sharpen, grayscale and Sobel edge detection to a stored image and displays it over VGA, with split screen and side by side views for comparison. The engine is a state machine controlling a small datapath: it reads each pixel's 3×3 neighborhood from a copy of the image that is never changed, applies weights that are powers of two using only shifts and adds, handles negative weights with separate unsigned accumulators and clamping, and recomputes the full image in roughly 3 to 15 ms, faster than one screen refresh.

The design was verified pixel by pixel against a software reference model, both for the engine alone and for the complete system at the VGA output. Testing on real hardware also uncovered a metastability bug, which was fixed with a synchronizer and a recoverable state machine.

Possible extensions include reading the 9 neighbors in parallel with line buffers (about 9× faster), blurring before edge detection as in the Canny edge detector, and larger 5×5 kernels.

## 7. Citations and borrowed work

**Course starter code.** Dr. Peter Jamieson's DE1-SoC VGA examples ("VGA_ON_DE1_SOC_2024", project 4 `vga_driver_to_frame_buf`), provided for ECE 287 ([course page](http://www.drpeterjamieson.com/teaching.html)).

| File | Status | Notes |
|---|---|---|
| [`vga_driver.v`](https://github.com/Pluse03/FPGAImageFilters/blob/main/vga_driver.v) | Unchanged | VGA timing |
| [`vga_frame_driver.v`](https://github.com/Pluse03/FPGAImageFilters/blob/main/vga_frame_driver.v) | Unchanged | Frame buffer, double buffering, 4× scaling |
| [`vga_frame.v`](https://github.com/Pluse03/FPGAImageFilters/blob/main/vga_frame.v), `.qip`, `_bb.v` | Unchanged | Quartus block RAM configuration |
| [`debounce.v`](https://github.com/Pluse03/FPGAImageFilters/blob/main/debounce.v) | Modified | Fixes marked in the file (see Section 5) |
| [`gaussian_blur_vga.v`](https://github.com/Pluse03/FPGAImageFilters/blob/main/gaussian_blur_vga.v) | Modified | Based on `vga_driver_to_frame_buf.v`: kept the ports, debounce hookup and frame driver, and replaced the code that wrote pixels with the buttons with the synchronizer, source memory, filter engine and status display |
| `gaussian_blur_vga.qsf` | Modified | Starter pin assignments, with the top level name and file list changed |
| `scripts/make_mif.py` | Rewritten | Python version of the starter MATLAB image script, with the `%02x` fix |

**Highlighted changes to the starter code** (each link opens the file with those lines highlighted):

| Change | Lines |
|---|---|
| Synchronizer added before the debounce | [`gaussian_blur_vga.v` lines 57 to 77](https://github.com/Pluse03/FPGAImageFilters/blob/main/gaussian_blur_vga.v#L57-L77) |
| Debounce now uses the synchronized switches | [`gaussian_blur_vga.v` line 84](https://github.com/Pluse03/FPGAImageFilters/blob/main/gaussian_blur_vga.v#L84) |
| Unused displays turned off (`7'h00` changed to `7'h7F`) | [`gaussian_blur_vga.v` lines 44 to 47](https://github.com/Pluse03/FPGAImageFilters/blob/main/gaussian_blur_vga.v#L44-L47) |
| Frame buffer write signals changed from `reg` to `wire` | [`gaussian_blur_vga.v` lines 95 to 97](https://github.com/Pluse03/FPGAImageFilters/blob/main/gaussian_blur_vga.v#L95-L97) |
| New section: source image, filter engine, LEDs and HEX0 (replaces the button code) | [`gaussian_blur_vga.v` lines 126 to 190](https://github.com/Pluse03/FPGAImageFilters/blob/main/gaussian_blur_vga.v#L126-L190) |
| Debounce fix 1: `MAYBE_ZERO` goes to `ZERO` | [`debounce.v` line 94](https://github.com/Pluse03/FPGAImageFilters/blob/main/debounce.v#L94) |
| Debounce fix 2: output starts at 0 | [`debounce.v` lines 109 and 116](https://github.com/Pluse03/FPGAImageFilters/blob/main/debounce.v#L109-L116) |
| Debounce fix 3: invalid states go back to `START` | [`debounce.v` line 99](https://github.com/Pluse03/FPGAImageFilters/blob/main/debounce.v#L99) |

**New for this project:** [`blur_engine.v`](https://github.com/Pluse03/FPGAImageFilters/blob/main/blur_engine.v), the synchronizer and status display in `gaussian_blur_vga.v`, `sim/tb_blur_engine.v`, `sim/tb_top.v`, `sim/vga_frame_sim.v` and `scripts/check_results.py`.

**AI assistance.** Claude (Anthropic) was used to help write and debug the Verilog, testbenches and scripts, and to help draft this report. All code was simulated, tested on the board and reviewed.

**References**
- [Kernel (image processing)](https://en.wikipedia.org/wiki/Kernel_(image_processing)), Wikipedia: convolution kernels, including the 3×3 Gaussian approximation and sharpen kernel
- [Sobel operator](https://en.wikipedia.org/wiki/Sobel_operator), Wikipedia
- [VGA video timing](https://web.mit.edu/6.111/www/labkit/vga.shtml), MIT 6.111