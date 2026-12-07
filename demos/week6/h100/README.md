# Week 6 demos on an H100

These notebooks need an H100 GPU. They are the versions used for the recorded Week 6 demos. Students on the free Colab tier should use the T4 notebooks in `demos/week6/`.

Each notebook here covers the same idea as its T4 counterpart, at the scale shown in the lecture: real model sizes, H100 bandwidth and the numbers shown in the lecture. If you have an H100, run these to reproduce the lecture results. If you do not, the T4 notebooks teach the same method.

## How to run a notebook
1. Click the **Open in Colab** badge at the top of the notebook, or in the table below.
2. Select the GPU: **Runtime > Change runtime type > H100 GPU**. H100 runtimes need Colab Pro or Colab compute units. Any other machine with an H100 and PyTorch 2.6 or later also works.
3. Run the cells in order with **Shift+Enter**, or use **Runtime > Run all**.
4. Answer each *Prediction* question before you run the cell under it, then check your answer against the **Read the result** notes.
5. To keep your results, use **File > Download > Download .ipynb**. The downloaded file keeps the outputs.

On a dedicated H100 all five notebooks together take under 5 minutes. Colab is slower: allow 10 to 15 minutes for the decode-loop notebook, mostly for the version 1 recompiles.

## The notebooks

| Notebook | Module | Lecture topics | Time | T4 version |
|---|---|---|---|---|
| [Bound_One_Decode_Step_H100.ipynb](Bound_One_Decode_Step_H100.ipynb) | Module 1: Roofline analysis | the roofline, bounding one decode step | about 2 min | [Decode_Step_Bound_Demo_Colab.ipynb](../Decode_Step_Bound_Demo_Colab.ipynb) |
| [One_Kernel_Two_Memory_Levels_H100.ipynb](One_Kernel_Two_Memory_Levels_H100.ipynb) | Module 2: Bytes per memory level | one arithmetic intensity per level | about 2 min | [Memory_Levels_Demo_Colab.ipynb](../Memory_Levels_Demo_Colab.ipynb) |
| [Decode_Loop_Profile_Demo_H100.ipynb](Decode_Loop_Profile_Demo_H100.ipynb) | Module 3: The overhead term | overhead patterns in a trace, the slow decode loop | about 15 min | [Decode_Loop_Profile_Demo_Colab.ipynb](../Decode_Loop_Profile_Demo_Colab.ipynb) |
| [Four_Ways_To_Benchmark_Wrong_H100.ipynb](Four_Ways_To_Benchmark_Wrong_H100.ipynb) | Module 4: Benchmarking and the cost model | benchmarking compiled code | about 1 min | [Benchmarking_Rules_Demo_Colab.ipynb](../Benchmarking_Rules_Demo_Colab.ipynb) |
| [Buckets_And_Warmup_H100.ipynb](Buckets_And_Warmup_H100.ipynb) | Module 5: The serving runtime | bucketing, warmup and compile guards | about 3 min | [Buckets_And_Warmup_Demo_Colab.ipynb](../Buckets_And_Warmup_Demo_Colab.ipynb) |

## What to expect
The values below come from an H100 run with the PyTorch release current when the course was recorded. They show what a correct run looks like. Other GPUs and releases give different numbers, but the same pattern.

### Bound one decode step
- About 8.03 B parameters and 16.1 GB of weights. About 15 GB is read per step, because the embedding table is only gathered.
- The KV cache is 128 KB per token.
- The H100 bound is about 4.5 to 4.8 ms. The measured step is within about 40 percent of the bound at measured bandwidth (measured / bound was 1.32 in the course run).
- In the batch sweep, the step time stays flat up to a batch of several dozen and then rises.

### One kernel on two memory levels
- When the working set fits in L2, the kernel runs about 2.5x above the device memory roof on an H100. The T4 version gives about 2x.
- Past the L2 size, both GPUs fall back to about 1x.

### Profile a decode loop
- The bound is about 1 ms per step.
- Version 1 recompiles, hits the limit of 8 and then runs eagerly.
- Version 2 has 2 compiled regions, 1 `.item()` and 1 host-to-device copy per step.
- Version 3 has 1 compiled region and no `.item()`.
- Version 4 has 1 graph launch per step and is the closest to the bound.
- The generated tokens match across versions, or differ only late in the sequence because of BF16 rounding.
- The notebook writes `trace_version1.json` to `trace_version4.json`. Download them from the Colab Files panel and open them at https://ui.perfetto.dev. Section 10 of the notebook explains what to look for.

### Four ways to benchmark wrong
- The cold first call is thousands of times the steady step.
- The no-sync time is far below the synced time.
- The profiled run is slower than the unprofiled one.
- The planted recompile gives a spread far above 1.1 and 1 new graph in the timed window.
- The correct benchmark is VALID, with a spread near 1.

### Buckets and warmup
- The 600-token request is 71 percent padding with the coarse buckets and 41 percent with the fine ones.
- The fine set takes longer to warm up and needs less total prefill time.
- The compile guard fires on the unbucketed request.
- Without the guard, that request compiles on the serving path.

## If a cell fails
- `torch.compiler.set_stance` needs PyTorch 2.6 or later. Use Colab's default runtime or update PyTorch.
- Triton must be the version that ships with your PyTorch. Do not install a separate Triton package.
- `CUDA out of memory`: use **Runtime > Restart session** and run all cells again.
- Each notebook ends with an **If something goes wrong** section for problems specific to that demo.
