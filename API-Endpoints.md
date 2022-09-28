### 1. .../api/datasets/sampleData
> `Post request(JSON)`:>  "data": { "GBM" }
> - Outputs all the samples, ranges for selected cancer.

### 2. .../api/datasets/samples
> `Post request(JSON)`:>  "data": {
> 		"cancerType": "GBM",
> 		}
### 3. .../api/datasets/signatureData
> `Post request(JSON)`:>  "data": {
> 		"cancerType": "GBM",
> 		"selectedField": {"key": "psi_tcga_gbm_r1_v2_vs_others"},
> 		}
### 4. .../api/datasets/updateSignatures
### 5. .../api/datasets/matchedCoordinates
### 6. .../api/datasets/genes
### 7. .../api/datasets/heatmapData
### 8. .../api/datasets/singleUidData
### 9. .../api/datasets/interactiveFilter