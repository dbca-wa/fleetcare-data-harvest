# Fleetcare data harvest service

A basic web service to act as a webhook for an Azure EventGrid subscription (BlobCreated events),
ingest data from uploaded blobs, and create tracking data within the Resource Tracking database.

## Installation

Dependencies for this project are managed using [uv](https://docs.astral.sh/uv/).
This project requires Python 3.13 or newer. With uv installed, change into the project directory and run:

    uv sync

Activate the virtualenv like so:

    source .venv/bin/activate

To run Python commands in the activated virtualenv, thereafter run them like so:

    python manage.py

Manage new or updated project dependencies with uv also, like so:

    uv add newpackage==1.0

## Environment variables

This project loads environment variables from a `.env` file using **python-dotenv**:

    DATABASE_URL=postgresql+psycopg://USER:PASSWORD@HOST:5432/DATABASE_NAME
    AZURE_STORAGE_CONNECTION_STRING=AzureConnectionString
    AZURE_CONTAINER=container

## Usage

Run a local copy of the application like so:

    flask --app fleetcare_data_harvest run --debug --port 8080 --reload
    # Serve via Gunicorn:
    gunicorn 'fleetcare_data_harvest:create_app()' --config gunicorn.py --reload

## Testing

Set up a test database (if required), and run unit tests using `pytest`:

    pytest -s --pdb --dburl postgresql+psycopg://user:password@hostname/dbname

## Docker image

Builds are defined in `docker-bake.hcl`. To build a local image for your
native platform (`ghcr.io/dbca-wa/fleetcare-data-harvest:dev`) and load it into Docker:

    docker buildx bake local

Run the image locally in a container like so:

    docker container run --rm -p 8080:8080 --env-file .env ghcr.io/dbca-wa/fleetcare-data-harvest:dev

To build and push a multi-arch image manually (without waiting for CI, requires
`--push` and a `docker-container` builder):

    TAG=v1.2.3 docker buildx bake --push app

## Pre-commit hooks

This project includes the following pre-commit hooks:

- TruffleHog (credential scanning): <https://github.com/trufflesecurity/trufflehog>

The TruffleHog hook is a local `system` hook, so the `trufflehog` binary must
be installed on your `PATH` separately. Install the pre-commit hooks locally
like so (with the virtualenv activated first):

    pre-commit install
