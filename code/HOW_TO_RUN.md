# How to run the FasalRakshak Milestone-2 notebook

This notebook was tested before you got it. Every cell ran without errors on a tiny practice run (30 photos per class, 1 epoch, on a CPU). The real run with all the data happens on your Colab GPU, so the accuracy numbers will come from your run.

## Steps (about 15 to 25 minutes)

1. Open https://colab.research.google.com and sign in with your Google account.
2. Click **File → Upload notebook** and pick `FasalRakshak_Milestone2.ipynb`.
3. Click **Runtime → Change runtime type → T4 GPU → Save**.
4. Click **Runtime → Run all**.
5. Wait. Section 1 should print `GPU: [PhysicalDevice(...GPU...)]`. If it says `NONE`, step 3 did not work, so do it again.
6. Downloads in sections 2 and 6 take 1 to 2 minutes. Training in section 4 takes about 10 minutes.
7. At the end of section 10, a file `fasal_outputs.zip` downloads by itself. If your browser blocks it, click **Allow**. You can also get it from the folder icon on the left.
8. Section 11 prints a link ending in `.gradio.live`. Open it on your phone or laptop. The link works for 72 hours while the Colab tab stays open.

## No GPU? (CPU mode)

If Colab gives you no T4, the notebook switches to **CPU mode** by itself. Section 1 prints `CPU MODE`. It uses 500 photos per class, 160×160 images, and 3+4 epochs.
- On 2 CPU cores it ran in about 5 minutes in my test. Free Colab CPUs are slower, so expect roughly 20 to 40 minutes.
- My CPU-mode test reached about **84% lab accuracy**. A full GPU run should score higher. The report must say which mode was used; the RESULTS block includes `cpu_mode`.

## What to send back to me

1. **The RESULTS block.** In section 10, copy everything between `===== RESULTS` and `===== END RESULTS =====` and paste it here.
2. **`fasal_outputs.zip`.** It holds the 5 figures, `results.json` and the trained model (about 9 MB):
   - `fig_training_curves.png`
   - `fig_confusion_lab.png`
   - `fig_confusion_field.png`
   - `fig_lab_vs_field.png`
   - `fig_gradcam.png`
3. **3 app screenshots:**
   - a Hindi result for a tomato leaf photo,
   - an English result,
   - a "not sure" result. Try a photo of something that is not a leaf, such as a hand or a wall.
4. **A screenshot of the TC1 to TC10 output** from section 9.

## If something goes wrong

- **A cell shows a red error:** take a screenshot of the error and send it to me. Do not change the code yourself.
- **"Runtime disconnected" or out of GPU time:** wait a few hours, or try another Google account, then click Run all again.
- **The git download fails:** run that cell again. It is usually a short network hiccup.
- **There is no voice in the app:** the voice uses Google's text-to-speech over the internet. Everything else still works.

## Things you should know when you explain it

- **Data:** PlantVillage has 10 tomato classes (9 diseases + healthy), about 18,000 lab photos. We split them 70% train, 10% validation and 20% test, stratified, with seed 42.
- **Field test:** we test on PlantDoc tomato photos. These are real field photos that the model never trains on.
  - PlantDoc has **no Target spot** folder, so field scores cover the 9 classes it does have.
  - PlantDoc has only **2 spider-mite photos**, so that one class's field score means little.
- **Expected:** lab accuracy around 95% or more. Field accuracy will be much lower. That drop is the main finding of the project (the lab-to-field gap). Section 6 also shows how many field photos the 60% rule rejects as "not sure", and the accuracy on the ones it does answer.
- **TC1** passes only when the trained model is confident and correct-looking on a real test leaf. That is why it failed in my untrained practice run. It should pass after real training.
- **The model file** is about 9.7 MB (NFR4 says under 15 MB). A single photo took about 160 ms on a CPU; it will be faster on the GPU.
