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

input arguments, the following is required
1. Perform pca
To perform a dimensionality reduction with pca the following input arguments are required: 
```
encoded data = perform_pca(arrx2_float_data,
	          int_comp: int = 16,
	          str_saving_path: str =".",
	          bool_standardize: bool = True)

```
Your input data should be a two-dimensional numpy array (e.g. (_200_, _#spectra_), `np.ndarray, np.float32`), the numper of components *int_comp* should be an integer, a saving path is required as a string and your data can be standarized, such that every spectrum has a mean of 0 and a standard deviation of 1.

### Uniform manifold approximation and projection
Text


### Fully connected contractive autoencoder
Text


### Stacked contractive autoencoder
Text