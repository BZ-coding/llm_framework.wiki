Welcome to the llm_framework wiki!


pip install -v --disable-pip-version-check --no-cache-dir --no-build-isolation --global-option="--cpp_ext" --global-option="--cuda_ext" ./

https://github.com/NVIDIA/apex/issues/1702











accelerate launch --config_file accelerate_megatron_config.yaml train_no_trainer.py








accelerate launch --num_processes=2 --use_fsdp train_with_trainer.py