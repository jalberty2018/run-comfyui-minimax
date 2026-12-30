# Environment variables for MiniMax templates

## Public

### MiniMax Music 3

```bash
VRAM_THRESHOLD=16
VRAM_THRESHOLD_BLACKWELL=16
HF_MODEL_HVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-Music-3
HF_MODEL_HVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_music3_dit_fp16.safetensors
HF_MODEL_LVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-Music-3
HF_MODEL_LVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_music3_dit_int8_convrot.safetensors
HF_MODEL_TEXT_ENCODERS1=Comfy-Org/MiniMax-Music-3
HF_MODEL_TEXT_ENCODERS_FILENAME1=text_encoders/minimax_music3_text_encoder_pruned_int8_convrot.safetensors
HF_MODEL_VAE1=Comfy-Org/MiniMax-Music-3
HF_MODEL_VAE_FILENAME1=vae/minimax_music3_dav.safetensors
WORKFLOW1=https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_minimax_music_3.json
```

### MiniMax-H3 Base FL2VA

```bash
VRAM_THRESHOLD=40
VRAM_THRESHOLD_BLACKWELL=40
HF_MODEL_HVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-H3
HF_MODEL_HVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors
HF_MODEL_LVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-H3
HF_MODEL_LVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors
HF_MODEL_TEXT_ENCODERS1=ethanfel/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot
HF_MODEL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_h3_ultra_uncensored_heretic_int8_convrot.safetensors
HF_MODEL_BLACKWELL_TEXT_ENCODERS1=sakamakismile/Qwen3-VL-32B-Heretic-MiniMax-H3-NVFP4
HF_MODEL_BLACKWELL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors
HF_MODEL_VAE1=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME1=vae/minimax_h3_audio_vae_fp32.safetensors
HF_MODEL_VAE2=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME2=vae/minimax_h3_video_vae_int8_convrot.safetensors
HF_MODEL_VAE3=indhic-ai/MiniMax-H3-CrispVAE
HF_MODEL_VAE_FILENAME3=minimax_h3_crispvae_enc_int8_convrot.safetensors
HF_MODEL_VAE_APPROX1=Kijai/MiniMax-H3-TAE
HF_MODEL_VAE_APPROX_FILENAME1=vae_approx/taeh3.safetensors
HF_MODEL_LORA1=larryvrh/MiniMax-H3-Turbo-Lora
HF_MODEL_LORA_FILENAME1=minimax_h3_turbo_v4_step600_ema.safetensors
HF_MODEL_LORA2=lightx2v/Minimax-h3-Turbo
HF_MODEL_LORA_FILENAME2=minimax_h3_fl2v_turbo_4step_v1.2_768p_comfyui_bf16.safetensors
HF_MODEL_LORA3=lightx2v/Minimax-h3-Turbo
HF_MODEL_LORA_FILENAME3=minimax_h3_fl2v_turbo_8step_v1.2_768p_comfyui_bf16.safetensors
HF_MODEL_HVRAM_FILE3=drbaph/Hyperflow-Comfyui
HF_MODEL_HVRAM_FILE_FILENAME3=custom_node_hyperflow_8step_v1.0_comfyui.safetensors
HF_MODEL_HVRAM_FILE_DIR3=models/hyperflow
HF_MODEL_LVRAM_FILE3=drbaph/Hyperflow-Comfyui
HF_MODEL_LVRAM_FILE_FILENAME3=custom_node_hyperflow_8step_v1.0_comfyui_pruned.safetensors
HF_MODEL_LVRAM_FILE_DIR3=models/hyperflow
HF_MODEL_LORA4=Comfy-Org/MiniMax-H3
HF_MODEL_LORA_FILENAME4=loras/pika_h3_flex_fl2va_v1_bf16.safetensors
HF_MODEL_LATENT_UPSCALE1=LBH-123-AI/Minimax_h3_latent_Upscaler
HF_MODEL_LATENT_UPSCALE_FILENAME1=minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors
WORKFLOW1=https://provisioning.rozenlaan.site/minimax/fl2va/fl2va-pod.json
WORKFLOW2=https://provisioning.rozenlaan.site/minimax/fl2va/t2va-pod.json
WORKFLOW3=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-fl2va-t2va-director-pod.json
WORKFLOW4=https://provisioning.rozenlaan.site/minimax/fl2va/Turbo-fl2va-pod.json
WORKFLOW5=https://provisioning.rozenlaan.site/minimax/fl2va/Turbo-t2va-pod.json
WORKFLOW6=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-fl2va-pod.json
WORKFLOW7=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-t2va-pod.json
WORKFLOW8=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-pod.json
WORKFLOW9=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-t2va-pod.json
WORKFLOW10=https://provisioning.rozenlaan.site/minimax/prompt-generator-tail-pod.json
WORKFLOW11=https://provisioning.rozenlaan.site/minimax/fl2va/Pikaflex-fl2va-pod.json
WORKFLOW12=https://provisioning.rozenlaan.site/minimax/fl2va/Pikaflex-t2va-pod.json
WORKFLOW13=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-encrypt-pod.json
WORKFLOW14=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-prefixstream-pod.json
```

### MiniMax-H3 Base FL2VA with QWEN prompt generator provisioning

```bash
VRAM_THRESHOLD=40
VRAM_THRESHOLD_BLACKWELL=40
HF_MODEL_HVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-H3
HF_MODEL_HVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors
HF_MODEL_LVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-H3
HF_MODEL_LVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors
HF_MODEL_TEXT_ENCODERS1=ethanfel/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot
HF_MODEL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_h3_ultra_uncensored_heretic_int8_convrot.safetensors
HF_MODEL_BLACKWELL_TEXT_ENCODERS1=sakamakismile/Qwen3-VL-32B-Heretic-MiniMax-H3-NVFP4
HF_MODEL_BLACKWELL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors
HF_MODEL_VAE1=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME1=vae/minimax_h3_audio_vae_fp32.safetensors
HF_MODEL_VAE2=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME2=vae/minimax_h3_video_vae_int8_convrot.safetensors
HF_MODEL_VAE3=indhic-ai/MiniMax-H3-CrispVAE
HF_MODEL_VAE_FILENAME3=minimax_h3_crispvae_enc_int8_convrot.safetensors
HF_MODEL_VAE_APPROX1=Kijai/MiniMax-H3-TAE
HF_MODEL_VAE_APPROX_FILENAME1=vae_approx/taeh3.safetensors
HF_MODEL_LORA1=larryvrh/MiniMax-H3-Turbo-Lora
HF_MODEL_LORA_FILENAME1=minimax_h3_turbo_v4_step600_ema.safetensors
HF_MODEL_LORA2=lightx2v/Minimax-h3-Turbo
HF_MODEL_LORA_FILENAME2=minimax_h3_fl2v_turbo_4step_v1.2_768p_comfyui_bf16.safetensors
HF_MODEL_LORA3=lightx2v/Minimax-h3-Turbo
HF_MODEL_LORA_FILENAME3=minimax_h3_fl2v_turbo_8step_v1.2_768p_comfyui_bf16.safetensors
HF_MODEL_HVRAM_FILE3=drbaph/Hyperflow-Comfyui
HF_MODEL_HVRAM_FILE_FILENAME3=custom_node_hyperflow_8step_v1.0_comfyui.safetensors
HF_MODEL_HVRAM_FILE_DIR3=models/hyperflow
HF_MODEL_LVRAM_FILE3=drbaph/Hyperflow-Comfyui
HF_MODEL_LVRAM_FILE_FILENAME3=custom_node_hyperflow_8step_v1.0_comfyui_pruned.safetensors
HF_MODEL_LVRAM_FILE_DIR3=models/hyperflow
HF_MODEL_FILE1=aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF
HF_MODEL_FILE_FILENAME1=Qwen4-35B-A3B-heretic-uncensored-Q4_K_M.gguf
HF_MODEL_FILE_DIR1=models/LLM/Qwen4
HF_MODEL_FILE2=aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF
HF_MODEL_FILE_FILENAME2=mmproj-Qwen4-35B-A3B-heretic-uncensored-BF16.gguf
HF_MODEL_FILE_DIR2=models/LLM/Qwen4
HF_MODEL_LORA4=Comfy-Org/MiniMax-H3
HF_MODEL_LORA_FILENAME4=loras/pika_h3_flex_fl2va_v1_bf16.safetensors
HF_MODEL_LATENT_UPSCALE1=LBH-123-AI/Minimax_h3_latent_Upscaler
HF_MODEL_LATENT_UPSCALE_FILENAME1=minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors
WORKFLOW1=https://provisioning.rozenlaan.site/minimax/fl2va/fl2va-pod.json
WORKFLOW2=https://provisioning.rozenlaan.site/minimax/fl2va/t2va-pod.json
WORKFLOW3=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-fl2va-t2va-director-pod.json
WORKFLOW4=https://provisioning.rozenlaan.site/minimax/fl2va/Turbo-fl2va-pod.json
WORKFLOW5=https://provisioning.rozenlaan.site/minimax/fl2va/Turbo-t2va-pod.json
WORKFLOW6=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-fl2va-pod.json
WORKFLOW7=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-t2va-pod.json
WORKFLOW8=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-prompt-generator-qwenvl-pod.json
WORKFLOW9=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-t2va-prompt-generator-qwenvl-pod.json
WORKFLOW10=https://provisioning.rozenlaan.site/minimax/fl2va/prompt-generator-qwenvl-fl2va-pod.json
WORKFLOW11=https://provisioning.rozenlaan.site/minimax/fl2va/Pikaflex-fl2va-prompt-generator-qwenvl-pod.json
WORKFLOW12=https://provisioning.rozenlaan.site/minimax/fl2va/Pikaflex-t2va-prompt-generator-qwenvl-pod.json
WORKFLOW13=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-prompt-generator-qwenvl-encrypt-pod.json
WORKFLOW14=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-prefixstream-pg-qwenvl-pod.json
```

### MiniMax-H3 Base Ref2VA

```bash
VRAM_THRESHOLD=40
VRAM_THRESHOLD_BLACKWELL=40
HF_MODEL_HVRAM_DIFFUSION_MODELS2=Comfy-Org/MiniMax-H3
HF_MODEL_HVRAM_DIFFUSION_MODELS_FILENAME2=diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors
HF_MODEL_LVRAM_DIFFUSION_MODELS2=Comfy-Org/MiniMax-H3
HF_MODEL_LVRAM_DIFFUSION_MODELS_FILENAME2=diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors
HF_MODEL_TEXT_ENCODERS1=ethanfel/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot
HF_MODEL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_h3_ultra_uncensored_heretic_int8_convrot.safetensors
HF_MODEL_BLACKWELL_TEXT_ENCODERS1=sakamakismile/Qwen3-VL-32B-Heretic-MiniMax-H3-NVFP4
HF_MODEL_BLACKWELL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors
HF_MODEL_VAE1=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME1=vae/minimax_h3_audio_vae_fp32.safetensors
HF_MODEL_VAE2=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME2=vae/minimax_h3_video_vae_int8_convrot.safetensors
HF_MODEL_VAE3=indhic-ai/MiniMax-H3-CrispVAE
HF_MODEL_VAE_FILENAME3=minimax_h3_crispvae_enc_int8_convrot.safetensors
HF_MODEL_VAE_APPROX1=Kijai/MiniMax-H3-TAE
HF_MODEL_VAE_APPROX_FILENAME1=vae_approx/taeh3.safetensors
HF_MODEL_HVRAM_FILE4=drbaph/Hyperflow-Comfyui
HF_MODEL_HVRAM_FILE_FILENAME4=custom_node_hyperflow_8step_v1.0_comfyui.safetensors
HF_MODEL_HVRAM_FILE_DIR4=models/hyperflow
HF_MODEL_LVRAM_FILE4=drbaph/Hyperflow-Comfyui
HF_MODEL_LVRAM_FILE_FILENAME4=custom_node_hyperflow_8step_v1.0_comfyui_pruned.safetensors
HF_MODEL_LVRAM_FILE_DIR4=models/hyperflow
HF_MODEL_LORA1=Comfy-Org/MiniMax-H3
HF_MODEL_LORA_FILENAME1=loras/pika_h3_flex_ref2va_v1_bf16.safetensors
HF_MODEL_LATENT_UPSCALE1=LBH-123-AI/Minimax_h3_latent_Upscaler
HF_MODEL_LATENT_UPSCALE_FILENAME1=minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors
WORKFLOW1=https://provisioning.rozenlaan.site/minimax/ref2va/ref2va-pod.json
WORKFLOW2=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-refmod-pod.json
WORKFLOW3=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-builder-refmod-pod.json
WORKFLOW4=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-director-pod.json
WORKFLOW5=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-omnichar-pod.json
WORKFLOW6=https://provisioning.rozenlaan.site/multiple/omnichar-character-encode-pod.json
WORKFLOW7=https://provisioning.rozenlaan.site/minimax/prompt-generator-tail-pod.json
WORKFLOW8=https://provisioning.rozenlaan.site/minimax/ref2va/Pikaflex-ref2va-prompt-builder-refmod-pod.json
WORKFLOW9=https://provisioning.rozenlaan.site/minimax/ref2va/Pikaflex-ref2va-refmod-pod.json
WORKFLOW10=https://provisioning.rozenlaan.site/minimax/ref2va/Pikaflex-character-sheet-designer-pod.json
WORKFLOW11=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-builder-encrypt-pod.json
WORKFLOW12=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prefixstream-pod.json
```

### MiniMax-H3 Base Ref2VA with QWEN prompt enhancement

```bash
VRAM_THRESHOLD=40
VRAM_THRESHOLD_BLACKWELL=40
HF_MODEL_HVRAM_DIFFUSION_MODELS2=Comfy-Org/MiniMax-H3
HF_MODEL_HVRAM_DIFFUSION_MODELS_FILENAME2=diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors
HF_MODEL_LVRAM_DIFFUSION_MODELS2=Comfy-Org/MiniMax-H3
HF_MODEL_LVRAM_DIFFUSION_MODELS_FILENAME2=diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors
HF_MODEL_TEXT_ENCODERS1=ethanfel/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot
HF_MODEL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_h3_ultra_uncensored_heretic_int8_convrot.safetensors
HF_MODEL_BLACKWELL_TEXT_ENCODERS1=sakamakismile/Qwen3-VL-32B-Heretic-MiniMax-H3-NVFP4
HF_MODEL_BLACKWELL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors
HF_MODEL_VAE1=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME1=vae/minimax_h3_audio_vae_fp32.safetensors
HF_MODEL_VAE2=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME2=vae/minimax_h3_video_vae_int8_convrot.safetensors
HF_MODEL_VAE3=indhic-ai/MiniMax-H3-CrispVAE
HF_MODEL_VAE_FILENAME3=minimax_h3_crispvae_enc_int8_convrot.safetensors
HF_MODEL_VAE_APPROX1=Kijai/MiniMax-H3-TAE
HF_MODEL_VAE_APPROX_FILENAME1=vae_approx/taeh3.safetensors
HF_MODEL_HVRAM_FILE4=drbaph/Hyperflow-Comfyui
HF_MODEL_HVRAM_FILE_FILENAME4=custom_node_hyperflow_8step_v1.0_comfyui.safetensors
HF_MODEL_HVRAM_FILE_DIR4=models/hyperflow
HF_MODEL_LVRAM_FILE4=drbaph/Hyperflow-Comfyui
HF_MODEL_LVRAM_FILE_FILENAME4=custom_node_hyperflow_8step_v1.0_comfyui_pruned.safetensors
HF_MODEL_LVRAM_FILE_DIR4=models/hyperflow
HF_MODEL_FILE1=aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF
HF_MODEL_FILE_FILENAME1=Qwen4-35B-A3B-heretic-uncensored-Q4_K_M.gguf
HF_MODEL_FILE_DIR1=models/LLM/Qwen4
HF_MODEL_FILE2=aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF
HF_MODEL_FILE_FILENAME2=mmproj-Qwen4-35B-A3B-heretic-uncensored-BF16.gguf
HF_MODEL_FILE_DIR2=models/LLM/Qwen4
HF_MODEL_LORA1=Comfy-Org/MiniMax-H3
HF_MODEL_LORA_FILENAME1=loras/pika_h3_flex_ref2va_v1_bf16.safetensors
HF_MODEL_LATENT_UPSCALE1=LBH-123-AI/Minimax_h3_latent_Upscaler
HF_MODEL_LATENT_UPSCALE_FILENAME1=minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors
WORKFLOW1=https://provisioning.rozenlaan.site/minimax/ref2va/ref2va-pod.json
WORKFLOW2=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-builder-refmod-pod.json
WORKFLOW3=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-director-pod.json
WORKFLOW4=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-generator-qwenvl-omnichar-pod.json
WORKFLOW5=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-generator-qwenvl-refmod-pod.json
WORKFLOW6=https://provisioning.rozenlaan.site/minimax/ref2va/prompt-generator-qwenvl-ref2va-pod.json
WORKFLOW7=https://provisioning.rozenlaan.site/multiple/omnichar-character-encode-pod.json
WORKFLOW8=https://provisioning.rozenlaan.site/minimax/ref2va/Pikaflex-ref2va-prompt-generator-qwenvl-refmod-pod.json
WORKFLOW9=https://provisioning.rozenlaan.site/minimax/ref2va/Pikaflex-character-sheet-designer-pod.json
WORKFLOW10=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-generator-qwenvl-encrypt-pod.json
WORKFLOW11=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prefixstream-pg-qwenvl-pod.json
```

## Private

### MiniMax Music 3

```bash
VRAM_THRESHOLD=16
VRAM_THRESHOLD_BLACKWELL=16
CIVITAI_TOKEN={{ RUNPOD_SECRET_CivitAI_API_KEY }}
HF_TOKEN={{ RUNPOD_SECRET_HF_TOKEN_WRITE }}
PASSWORD={{ RUNPOD_SECRET_CODE-SERVER-NEW }}
HF_MODEL_HVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-Music-3
HF_MODEL_HVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_music3_dit_fp16.safetensors
HF_MODEL_LVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-Music-3
HF_MODEL_LVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_music3_dit_int8_convrot.safetensors
HF_MODEL_TEXT_ENCODERS1=Comfy-Org/MiniMax-Music-3
HF_MODEL_TEXT_ENCODERS_FILENAME1=text_encoders/minimax_music3_text_encoder_pruned_int8_convrot.safetensors
HF_MODEL_VAE1=Comfy-Org/MiniMax-Music-3
HF_MODEL_VAE_FILENAME1=vae/minimax_music3_dav.safetensors
WORKFLOW1=https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_minimax_music_3.json
```

### MiniMax-H3 Base FL2VA

```bash
VRAM_THRESHOLD=40
VRAM_THRESHOLD_BLACKWELL=40
CIVITAI_TOKEN={{ RUNPOD_SECRET_CivitAI_API_KEY }}
HF_TOKEN={{ RUNPOD_SECRET_HF_TOKEN_WRITE }}
PASSWORD={{ RUNPOD_SECRET_CODE-SERVER-NEW }}
HF_MODEL_HVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-H3
HF_MODEL_HVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors
HF_MODEL_LVRAM_DIFFUSION_MODELS1=Comfy-Org/MiniMax-H3
HF_MODEL_LVRAM_DIFFUSION_MODELS_FILENAME1=diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors
HF_MODEL_TEXT_ENCODERS1=ethanfel/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot
HF_MODEL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_h3_ultra_uncensored_heretic_int8_convrot.safetensors
HF_MODEL_BLACKWELL_TEXT_ENCODERS1=sakamakismile/Qwen3-VL-32B-Heretic-MiniMax-H3-NVFP4
HF_MODEL_BLACKWELL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors
HF_MODEL_VAE1=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME1=vae/minimax_h3_audio_vae_fp32.safetensors
HF_MODEL_VAE2=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME2=vae/minimax_h3_video_vae_int8_convrot.safetensors
HF_MODEL_VAE3=indhic-ai/MiniMax-H3-CrispVAE
HF_MODEL_VAE_FILENAME3=minimax_h3_crispvae_enc_int8_convrot.safetensors
HF_MODEL_VAE_APPROX1=Kijai/MiniMax-H3-TAE
HF_MODEL_VAE_APPROX_FILENAME1=vae_approx/taeh3.safetensors
HF_MODEL_LORA1=larryvrh/MiniMax-H3-Turbo-Lora
HF_MODEL_LORA_FILENAME1=minimax_h3_turbo_v4_step600_ema.safetensors
HF_MODEL_LORA2=lightx2v/Minimax-h3-Turbo
HF_MODEL_LORA_FILENAME2=minimax_h3_fl2v_turbo_8step_v1.2_768p_comfyui_bf16.safetensors
HF_MODEL_LORA3=pablodawson/MiniMax-H3-360-Orbit-LoRA
HF_MODEL_LORA_FILENAME3=minimax_h3_flf2v_lora_v1.safetensors
HF_MODEL_HVRAM_FILE4=drbaph/Hyperflow-Comfyui
HF_MODEL_HVRAM_FILE_FILENAME4=custom_node_hyperflow_8step_v1.0_comfyui.safetensors
HF_MODEL_HVRAM_FILE_DIR4=models/hyperflow
HF_MODEL_LVRAM_FILE4=drbaph/Hyperflow-Comfyui
HF_MODEL_LVRAM_FILE_FILENAME4=custom_node_hyperflow_8step_v1.0_comfyui_pruned.safetensors
HF_MODEL_LVRAM_FILE_DIR4=models/hyperflow
HF_MODEL_FILE1=aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF
HF_MODEL_FILE_FILENAME1=Qwen4-35B-A3B-heretic-uncensored-Q4_K_M.gguf
HF_MODEL_FILE_DIR1=models/LLM/Qwen4
HF_MODEL_FILE2=aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF
HF_MODEL_FILE_FILENAME2=mmproj-Qwen4-35B-A3B-heretic-uncensored-BF16.gguf
HF_MODEL_FILE_DIR2=models/LLM/Qwen4
HF_MODEL_LORA4=LiconStudio/Minimax-H3-VBVR
HF_MODEL_LORA_FILENAME4=H3-Licon-VBVR-I2V.safetensors
HF_MODEL_LORA5=LS110824/minimax
HF_MODEL_LORA_FILENAME5=MMH3-RealismSlider-V1.safetensors
HF_MODEL_LORA6=Comfy-Org/MiniMax-H3
HF_MODEL_LORA_FILENAME6=loras/pika_h3_flex_fl2va_v1_bf16.safetensors
HF_MODEL_LORA7=PrunaAI/P-H3-Image-Comfy
HF_MODEL_LORA_FILENAME7=loras/p-h3-image_lora_bf16.safetensors
HF_MODEL_LATENT_UPSCALE1=LBH-123-AI/Minimax_h3_latent_Upscaler
HF_MODEL_LATENT_UPSCALE_FILENAME1=minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors
WORKFLOW1=https://provisioning.rozenlaan.site/minimax/fl2va/fl2va-pod.json
WORKFLOW2=https://provisioning.rozenlaan.site/minimax/fl2va/t2va-pod.json
WORKFLOW3=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-fl2va-t2va-director-pod.json
WORKFLOW4=https://provisioning.rozenlaan.site/minimax/fl2va/Turbo-fl2va-pod.json
WORKFLOW5=https://provisioning.rozenlaan.site/minimax/fl2va/Turbo-t2va-pod.json
WORKFLOW6=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-fl2va-pod.json
WORKFLOW7=https://provisioning.rozenlaan.site/minimax/fl2va/Lightx2v-t2va-pod.json
WORKFLOW8=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-pod.json
WORKFLOW9=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-t2va-pod.json
WORKFLOW10=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-prompt-generator-qwenvl-pod.json
WORKFLOW11=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-t2va-prompt-generator-qwenvl-pod.json
WORKFLOW12=https://provisioning.rozenlaan.site/minimax/fl2va/prompt-generator-qwenvl-fl2va-pod.json
WORKFLOW13=https://provisioning.rozenlaan.site/minimax/prompt-generator-tail-pod.json
WORKFLOW14=https://provisioning.rozenlaan.site/minimax/fl2va/Pikaflex-fl2va-prompt-generator-qwenvl-pod.json
WORKFLOW15=https://provisioning.rozenlaan.site/minimax/fl2va/Pikaflex-t2va-prompt-generator-qwenvl-pod.json
WORKFLOW16=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-prompt-generator-qwenvl-encrypt-pod.json
WORKFLOW17=https://provisioning.rozenlaan.site/minimax/fl2va/Hyperflow-fl2va-prefixstream-pg-qwenvl-pod.json
```

### MiniMax-H3 Base Ref2VA

```bash
VRAM_THRESHOLD=40
VRAM_THRESHOLD_BLACKWELL=40
CIVITAI_TOKEN={{ RUNPOD_SECRET_CivitAI_API_KEY }}
HF_TOKEN={{ RUNPOD_SECRET_HF_TOKEN_WRITE }}
PASSWORD={{ RUNPOD_SECRET_CODE-SERVER-NEW }}
HF_MODEL_HVRAM_DIFFUSION_MODELS2=Comfy-Org/MiniMax-H3
HF_MODEL_HVRAM_DIFFUSION_MODELS_FILENAME2=diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors
HF_MODEL_LVRAM_DIFFUSION_MODELS2=Comfy-Org/MiniMax-H3
HF_MODEL_LVRAM_DIFFUSION_MODELS_FILENAME2=diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors
HF_MODEL_TEXT_ENCODERS1=ethanfel/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot
HF_MODEL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_h3_ultra_uncensored_heretic_int8_convrot.safetensors
HF_MODEL_BLACKWELL_TEXT_ENCODERS1=sakamakismile/Qwen3-VL-32B-Heretic-MiniMax-H3-NVFP4
HF_MODEL_BLACKWELL_TEXT_ENCODERS_FILENAME1=qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors
HF_MODEL_VAE1=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME1=vae/minimax_h3_audio_vae_fp32.safetensors
HF_MODEL_VAE2=Comfy-Org/MiniMax-H3
HF_MODEL_VAE_FILENAME2=vae/minimax_h3_video_vae_int8_convrot.safetensors
HF_MODEL_VAE3=indhic-ai/MiniMax-H3-CrispVAE
HF_MODEL_VAE_FILENAME3=minimax_h3_crispvae_enc_int8_convrot.safetensors
HF_MODEL_VAE_APPROX1=Kijai/MiniMax-H3-TAE
HF_MODEL_VAE_APPROX_FILENAME1=vae_approx/taeh3.safetensors
HF_MODEL_HVRAM_FILE4=drbaph/Hyperflow-Comfyui
HF_MODEL_HVRAM_FILE_FILENAME4=custom_node_hyperflow_8step_v1.0_comfyui.safetensors
HF_MODEL_HVRAM_FILE_DIR4=models/hyperflow
HF_MODEL_LVRAM_FILE4=drbaph/Hyperflow-Comfyui
HF_MODEL_LVRAM_FILE_FILENAME4=custom_node_hyperflow_8step_v1.0_comfyui_pruned.safetensors
HF_MODEL_LVRAM_FILE_DIR4=models/hyperflow
HF_MODEL_FILE1=aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF
HF_MODEL_FILE_FILENAME1=Qwen4-35B-A3B-heretic-uncensored-Q4_K_M.gguf
HF_MODEL_FILE_DIR1=models/LLM/Qwen4
HF_MODEL_FILE2=aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF
HF_MODEL_FILE_FILENAME2=mmproj-Qwen4-35B-A3B-heretic-uncensored-BF16.gguf
HF_MODEL_FILE_DIR2=models/LLM/Qwen4
HF_MODEL_LORA1=LS110824/minimax
HF_MODEL_LORA_FILENAME1=MMH3-RealismSlider-V1.safetensors
HF_MODEL_LORA2=Comfy-Org/MiniMax-H3
HF_MODEL_LORA_FILENAME2=loras/pika_h3_flex_ref2va_v1_bf16.safetensors
HF_MODEL_LATENT_UPSCALE1=LBH-123-AI/Minimax_h3_latent_Upscaler
HF_MODEL_LATENT_UPSCALE_FILENAME1=minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors
WORKFLOW1=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-refmod-pod.json
WORKFLOW2=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-builder-refmod-pod.json
WORKFLOW3=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-director-pod.json
WORKFLOW4=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-omnichar-pod.json
WORKFLOW5=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-generator-qwenvl-omnichar-pod.json
WORKFLOW6=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-generator-qwenvl-refmod-pod.json
WORKFLOW7=https://provisioning.rozenlaan.site/minimax/ref2va/prompt-generator-qwenvl-ref2va-pod.json
WORKFLOW8=https://provisioning.rozenlaan.site/multiple/omnichar-character-encode-pod.json
WORKFLOW9=https://provisioning.rozenlaan.site/minimax/prompt-generator-tail-pod.json
WORKFLOW10=https://provisioning.rozenlaan.site/minimax/ref2va/Pikaflex-ref2va-prompt-generator-qwenvl-refmod-pod.json
WORKFLOW11=https://provisioning.rozenlaan.site/minimax/ref2va/Pikaflex-character-sheet-designer-pod.json
WORKFLOW12=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prompt-generator-qwenvl-encrypt-pod.json
WORKFLOW13=https://provisioning.rozenlaan.site/minimax/ref2va/Hyperflow-ref2va-prefixstream-pg-qwenvl-pod.json
```
