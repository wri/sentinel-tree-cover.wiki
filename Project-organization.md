Welcome to the restoration-mapper wiki!

# Data Storage Protocol

## Project data base
The projects are stored in a comma separated file with `lat`, `long`, `unique_path`, and `name`.
This is loaded into 4-predict and 4-download and indexed by the name or uniquue path.

## Data typing
everything in `raw/*` is int16
everything in `interim/*` is float32
everything in `procesesed/*` is int32
all calculuations are float32, all tensors are float32

## Data naming conventions
unique_path is created as the `country/admin1/name-uniqueid/`
local and cloud are separated with a `local_prefix` and `cloud_prefix`

## Data storage type
Currently hickle

## Data persistency
All data in raw/ is persistent, all other data is processed on demand and should be deleted from the respective folders before closing the docker containers
