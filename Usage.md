To try out the mentioned dimensionality reduction methods, a pre-configured docker is available on docker hub.


## Docker 

1. Install Docker for your operating system from [here](https://docs.docker.com/get-docker/).
2. Start Docker.
3. Get the Docker image from DockerHub via `docker pull bioinfbo/dimensionality_reduction:latest`
4. Run docker via `nvidia-docker run -it bioinfbo/dimensionality_reduction:latest` 



## Dimensionality Reduction Scripts

Run `python setup.py` to check if all scripts are working and are executed without an error. In a python shell, all functions will be available with ```from setup import * ```

### Principle component analysis
`PCA_tf2.py` offers functions to perform pca and load a pca model and evaluate test data:

To perform a dimensionality reduction with pca the following input arguments are required: 
```
encoded data = perform_pca(arrx2_float_data,
	                   int_comp: int = 16,
	                   str_saving_path: str ="",
	                   bool_standardize: bool = True)
```
Your input data should be a two-dimensional numpy array (e.g. (_200_, _spectra_), `np.ndarray, np.float32`), the number of components *int_comp* should be an integer, a saving path is required as a string and your data can be standardized, such that every spectrum has a mean of 0 and a standard deviation of 1. The pca model and the reduced data will be saved. The function returns your input data with shape (_200_, _int_comp_). Output files that will be saved are the encoded input data _PCA_encoded\_[int_comp]\_comp.npy_, the pca model _pca.pkl_ and the scaler if your data was standardized _scaler\_pca.pkl_.

To transform other data with your calculated pca model, use th following function:
```
encoded data = load_pca_model(arrx2_float_data,
			      str_data_name: str = "test",
			      int_comp: int = 16,
			      str_saving_path: str = "",
			      str_path_pca_model = None,
			      bool_standardize: bool = True,
			      str_path_scaler_model = None):
```
If str_path_pca_model and str_path_scaler_model is `None`, the function will try to load both models from str_saving_path with the default name of _pca.pkl_ and _scaler\_pca.pkl_. 


### Uniform manifold approximation and projection
Text


### Fully connected contractive autoencoder
Text


### Stacked contractive autoencoder
Text