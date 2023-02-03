To try out the mentioned dimensionality reduction methods, a pre-configured docker is available on docker hub.


## Docker 

1. Install Docker for your operating system from [here](https://docs.docker.com/get-docker/).
2. Start Docker.
3. Get the Docker image from DockerHub via `docker pull bioinfbo/dimensionality_reduction:latest`
4. Run docker via `nvidia-docker run -it bioinfbo/dimensionality_reduction:latest` 



## Dimensionality Reduction Scripts

Run `python setup.py` to check if all scripts are working and are executed without an error. In a python shell, all functions will be available with ```from setup import * ```

### Principle component analysis
`PCA_tf2.py` offers functions to perform PCA and load a PCA model and evaluate test data:

To perform a dimensionality reduction with PCA the following input arguments are required: 
```
encoded data = perform_pca(arrx2_float_data,
	                   int_comp: int = 16,
	                   str_saving_path: str ="",
	                   bool_standardize: bool = True)
```
Your input data should be a two-dimensional numpy array (e.g. (_200_, _spectra_), `np.ndarray, np.float32`), the number of components *int_comp* should be an integer, a saving path is required as a string and your data can be standardized, such that every spectrum has a mean of 0 and a standard deviation of 1. The PCA model and the reduced data will be saved. The function returns your input data with shape (_200_, _int_comp_). Output files that will be saved are the encoded input data _PCA_encoded\_[int_comp]\_comp.npy_, the PCA model _pca.pkl_ and the scaler if your data was standardized _scaler\_pca.pkl_.

To transform other data with your calculated PCA model, use the following function:
```
encoded data = load_pca_model(arrx2_float_data,
			      str_data_name: str = "test",
			      int_comp: int = 16,
			      str_saving_path: str = "",
			      str_path_pca_model = None,
			      bool_standardize: bool = True,
			      str_path_scaler_model = None):
```
If str_path_pca_model and str_path_scaler_model are `None`, the function will try to load both models from str_saving_path with the default name of _pca.pkl_ and _scaler\_pca.pkl_. 


### Uniform manifold approximation and projection
`UMAP_tf2.py` offers functions to perform UMAP and load a UMAP model and evaluate test data:

To perform a dimensionality reduction with UMAP the following input arguments are required:
```
encoded_data = perform_umap(arrx2_float_data,
			    str_saving_path: str = "",
			    int_comp: int = 16, 
			    int_neigh: int = 15, 
			    float_min_dist: float = 0.1,
			    str_metric: str = "correlation", 
			    bool_standardize: bool = True):
```
The function _perform_umap()_ covers the basic UMAP parameters: (https://umap-learn.readthedocs.io/en/latest/)
- _n\_neigh_: Number of neighbors that UMAP uses to learn a manifold structure. A smaller number refers to local structures vs a larger number concentrates on global ones. The default value is 15.
- _float\_min\_dist_: Distance measure on how tight the points in the lower dimension should be represented. The default value is 0.1 and the parameter value ranges from 0.0 to 0.99.
- _int\_comp_: Parameter for the dimensionality of the reduced data. The default value is here set to 16.
- _str\_metric_: Computes the distance between points with the metric parameter. The default metric is here set to correlation. A wide range of metrics are supported.

Output files that will be saved are the encoded input data _umap\_neigh15\_dist0.1\_metriccorrelation\_comp16\_train.npy'_, the UMAP model _umap\_neigh15\_dist0.1\_metriccorrelation_comp16_model.pkl_ and the scaler if your data was standardized _umap\_neigh15\_dist0.1_metriccorrelation\_comp16_scaler.pkl_.

To encode other data with your embedding model, use the following function:
```
encoded_data = load_umap_model(arrx2_float_data,
			       str_saving_path: str = "",
			       str_data_name: str = "test", 
			       str_path_umap_model = "umap_neigh15_dist0.1_metriccorrelation_comp2_model.pkl",
			       bool_standardize: bool = True,
			       str_path_scaler_model = "umap_neigh15_dist0.1_metriccorrelation_comp2_scaler.pkl")
```


### Fully connected contractive autoencoder
Text


### Stacked contractive autoencoder
Text