# BERT Model

torch-model-archiver --model-name BERTweetSentimentAnalysis --version 1.0 --model-file my_model/pytorch_model.bin --handler handler.py --extra-files "my_model/config.json,my_tokenizer/added_tokens.json,my_tokenizer/bpe.codes,my_tokenizer/special_tokens_map.json,my_tokenizer/tokenizer_config.json,my_tokenizer/vocab.txt,index_to_name.json" --export-path model_store



# Phi3 Model

torch-model-archiver --model-name Phi-3-mini-128k-instruct --version 1.0 --model-file phi-model/modeling_phi3.py --handler handler.py --extra-files "phi-model/config.json,phi-model/generation_config.json,phi-model/model-00002-of-00002.safetensors,phi-model/special_tokens_map.json,phi-model/tokenizer.model,phi-model/added_tokens.json,phi-model/configuration_phi3.py,phi-model/model-00001-of-00002.safetensors,phi-model/model.safetensors.index.json,phi-model/sample_finetune.py,phi-model/tokenizer.json,phi-model/tokenizer_config.json" --export-path model-store

