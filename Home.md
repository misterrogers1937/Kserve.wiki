# Welcome to the Kserve wiki!

## Problems faced during kserve integration for different models

1. Kserve provides native torchserve integration. However the torchserve CRD that is bundled by default, has a POD memory limit set to 2Gi. This means if we specify a pod memory request of more than 2Gi in kserve inferenceservices yaml file, the pod will not be spawned at all. To fix this, change the size in  the local file of the below repo file and increase to 32Gi.

https://github.com/kserve/kserve/blob/master/config/runtimes/kserve-torchserve.yaml

2. Kserve has an init container named storage-initializer. This copies the model content from the specified AWS S3/Azure blob/GS to the /mnt/models directory of the kserve-container. This starts up usually with a small memory size and will be OOMKilled while trying to copy large models. To fix this change the configmap that specifies the size for this container to the required value of say 8Gi.

3. Even though torchserve is started with a --model-store option, the config.properties specification for model-store is being used. Make sure this does not have quotes in the name, otherwise we will receive an error saying the storage class for "mnt/models/model-store" is not known.

4. maxBatchDelay in config.properties is a mandatory parameter while starting torchserve models. Without this there will be a Java error.

5. Make sure anonymous access is supported for the Azure container storage that hosts the mar file for torchserve.

6. Torchserve normally serves the model inference on port 8080. However kserve which is the envelope over torchserve also serves on 8080. So to avoid conflict change the inference port number and management port number in config.properties to 8085.