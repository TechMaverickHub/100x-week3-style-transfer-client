# 100x Week 3 — Client 1 Style Transfer (5 Variations)

**Assignment (Easy Level):**  
Client 1 has asked: *“Hey, I need my images generated in different styles. Can you help me with that?”*  

Your task: take the given **base image(s)** and generate **5 different style variations** using **IPAdapter**, while maintaining the subject’s identity and structure.  

---

## ✨ Workflow Overview
You will use **SDXL / ComfyUI** with **IPAdapter** to:  
- Apply **5 distinct reference styles** to the same input image.  
- Ensure **structure and subject** remain consistent.  
- Explore **stylistic diversity** (artistic, cinematic, illustrative, photorealistic, abstract, etc.) by swapping style reference images.  

---

## 📂 Repo Layout
- `inputs/` → base client image(s)  
- `workflows/` → ComfyUI workflow JSON (IPAdapter setup)  
- `outputs/` → generated style variations (5 per base image)  
- `styles/` → reference style images used for IPAdapter  

---

## 🚀 How to Run
1. Open **ComfyUI**.  
2. Load the workflow: `workflows/style_transfer_ipadapter.json`.  
3. Place the **base client image** inside `inputs/`.  
4. Add **5 different reference style images** into `styles/`.  
5. Run the workflow to generate outputs.  
6. Check results in `outputs/`.  

---

## ✅ Checklist
- [ ] Base client image(s) in `inputs/`  
- [ ] Style reference images in `styles/`  
- [ ] Workflow JSON in `workflows/`  
- [ ] Generated outputs saved in `outputs/`  

---

## 🎯 Learning Goals
- Practice **style transfer with IPAdapter** in ComfyUI.  
- Maintain subject **identity across different styles**.  
- Explore the **power of reference-driven style generation**.  

---

## 📜 License
MIT (repo). Generated images follow base model license.  
