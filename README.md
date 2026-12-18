# Miraj Ud Din | AI researcher and engineer

[Portfolio](https://miraj-ud-din-portfolio.vercel.app/) · [Academic CV](downloads/Miraj_Ud_Din_Academic_CV.pdf) · [ORCID](https://orcid.org/0009-0003-7415-8476) · [LinkedIn](https://www.linkedin.com/in/mirajuddin1357)

I study computer vision and explainable AI at The University of Agriculture, Peshawar, where I expect to complete my BS in Artificial Intelligence in June 2027. My current research asks how to select reliable training labels for mapping urban tree canopies in high-resolution images.

## Research

The [research section](https://miraj-ud-din-portfolio.vercel.app/#publications) includes studies in progress and submitted manuscripts. Each entry lists the stage reached by December 2026.

- **Urban tree canopy mapping**. Semi-supervised segmentation using confidence and consistency checks. Research in progress.
- **Brain tumor segmentation and classification**. Comparison of YOLO models and Grad-CAM on contrast-enhanced MRI. Submitted to PLOS ONE in October 2026.
- **Detection of people using mobility aids**. A study of tuned YOLOv10, submitted to Results in Engineering in December 2026.
- **Smartphone price prediction**. Comparison of 18 regression models. Submitted to the Journal of Computer Science in June 2026.
- **Mobility aid benchmarking**. Comparison of YOLOv8, YOLOv9 and YOLOv10 on the Freiburg Mobility Aids dataset.

## Projects

| Project | Source | Demo |
| --- | --- | --- |
| YOLO segmentation and explainability | [Code](https://github.com/mirajuddin1357/yolo-segmentation-xai-demo) | Example masks in the repository |
| Tanveer AI Assistant | [Code](https://github.com/mirajuddin1357/tanveer-rag-agent) | Chat interface in the repository |
| Brain MRI analysis | [Code](https://github.com/mirajuddin1357/Brain-Tumor-Seg-Cls-YOLO-XAI) | [Research app](https://brain-tumor-seg-cls-yolo-with-xai.streamlit.app/) |
| Smartphone price estimator | [Code](https://github.com/mirajuddin1357/Mobile-Price-Prediction) | [Estimator](https://mobile-price-prediction-1.streamlit.app/) |
| Credit card fraud detection | [Code](https://github.com/mirajuddin1357/Credit-Card-Fraud-Detection) | [Classifier](https://credit-card-fraud-detection-classification.streamlit.app/) |
| University knowledge graph | [Code](https://github.com/mirajuddin1357/University-Knowledge-Graph) | Example data and graph in the repository |

## Image sources

The MRI viewer shows three saved views from the same example in the research app. The elephant masks, chatbot screenshot and knowledge graph come from the project repositories. The tree canopy, wheelchair, phone and payment scenes are AI-generated illustrations. The adjustable tree overlay uses a simple color filter. No model runs in the portfolio itself.

## Running the site

The site uses HTML, CSS and JavaScript. From the repository root, run `python -m http.server 8000` and open [localhost](http://localhost:8000/). Vercel deploys the main branch.

In [index.html](index.html), the research cards open matching study templates. Each shared WebP image is stored once near the end of the file and referenced by its `data-image` key. The CV button links to the public PDF in `downloads/`. Keep its filename when revising the CV.

[Email](mailto:mirajuddin1357@gmail.com) · [GitHub](https://github.com/mirajuddin1357) · [Kaggle](https://www.kaggle.com/mirajuddin1357)
