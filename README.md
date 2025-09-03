Text-Guided Video Generation System using SDXL and SVD
======================================================

This project demonstrates a text-to-video generation pipeline that creates short video clips from a textual prompt. It leverages the power of Stability AI's advanced models: Stable Diffusion XL (SDXL) for generating a high-quality initial image and Stable Video Diffusion (SVD) for animating that image into a video. The system is designed to be memory-efficient by using CPU offloading, making it possible to run on platforms with limited VRAM like Kaggle and Colab.

Overview
--------

The core of this project is a two-step process:

1.  **Text-to-Image Generation**: First, a high-resolution and detailed image is generated from a user-provided text prompt. This is achieved using the SDXL Base model followed by a Refiner model to enhance the image quality.
    
2.  **Image-to-Video Animation**: The generated image is then used as the starting frame for the Stable Video Diffusion model, which animates it to create a short video clip.
    

This approach allows for the creation of visually appealing videos guided by simple text descriptions.

Workflow
--------

The video generation process is broken down into the following steps within the notebook:

1.  **Configuration and Setup**:
    
    *   The necessary libraries like torch and diffusers are imported.
        
    *   The device (GPU/CPU) and data type for the models are configured.
        
2.  **Loading SDXL Models**:
    
    *   The StableDiffusionXLPipeline (for the base model) and StableDiffusionXLImg2ImgPipeline (for the refiner model) are loaded from pretrained weights from Hugging Face.
        
    *   enable\_model\_cpu\_offload() is used to save VRAM by moving models to the CPU when they are not actively being used.
        
3.  **Generating the Initial Frame**:
    
    *   The user is prompted to enter a text description for the video.
        
    *   This prompt is used with the SDXL base and refiner pipelines to generate a high-quality initial image (1024x1024 pixels).
        
    *   The generated image is displayed to the user.
        
4.  **Model Cleanup and SVD Loading**:
    
    *   To free up VRAM, the SDXL models are deleted from memory, and the cache is cleared.
        
    *   The StableVideoDiffusionPipeline (SVD) is then loaded, also with CPU offloading enabled.
        
5.  **Video Generation**:
    
    *   The initial image is resized to the resolution expected by the SVD model (1024x576).
        
    *   The SVD pipeline is used to generate a sequence of video frames (25 frames in this case) based on the resized image.
        
6.  **Saving and Displaying the Video**:
    
    *   The generated frames are exported into an MP4 video file named generated\_video.mp4.
        
    *   The final video is displayed within the notebook for immediate viewing.
        

Prerequisites
-------------

*   A Python environment (like Kaggle or Google Colab).
    
*   A GPU is highly recommended for this project due to the size of the models. The notebooks are configured to run on a T4 GPU.
    
*   An internet connection to download the pretrained models.
    

Dependencies
------------

The following Python libraries are required. They can be installed using pip:

Bash

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pip install torch diffusers transformers accelerate   `

The notebook will handle the installation of these dependencies.

How to Use
----------

1.  Open one of the Jupyter notebooks (text-guided-img-vid-with-cat.ipynb or text-guided-img-vid-with-lion.ipynb).
    
2.  Run the cells sequentially.
    
3.  When prompted, enter a text description for the video you want to create (e.g., "a majestic lion walking in the savannah at sunset" or "a walking cat").
    
4.  The script will then proceed to generate the initial image, animate it, and finally display the generated video.
    

### Example

Here's an example of what to expect when running the notebook:

1.  **Input Prompt**: a majestic lion walking in the savannah at sunset
    
2.  **Generated Image**: A high-quality image of a lion in the savannah.
    
3.  **Generated Video**: A short video clip of the lion moving, created from the initial image.
