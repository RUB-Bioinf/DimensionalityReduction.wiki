To try out the mentioned dimensionality reduction methods, a pre-configured docker is available on docker hub.


## Docker 

1. Install Docker for your operating system from [here](https://docs.docker.com/get-docker/).
2. Start Docker.
3. Get the Docker image from DockerHub via `docker pull bioinfbo/dimensionality_reduction:latest`
4. Run docker via `nvidia-docker run -it bioinfbo/dimensionality_reduction:latest` 



## Dimensionality Reduction Scripts

Run `python setup.py` to check if all scripts are working and are executed without an error.

### Principle component analysis
`PCA_tf2.py` offers functions to perform pca and to load a pca model and evaluate test data:
1. perform pca
   `encoded data = perform_pca(arrx2_float_data,
	           int_comp: int = 16,
	           str_saving_path: str =".",
	           bool_standardize: bool = True)`


### Uniform manifold approximation and projection
Text


### Fully connected contractive autoencoder
Text


### Stacked contractive autoencoder
Text