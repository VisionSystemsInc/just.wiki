Using `pipenv` can be tricky.

**TODO** fill in

Part of the goal of using `pipenv` on a `just` project, is to reinstall the same packages in the `Pipfile.lock`. Currently this is harder than it needs to be

1. Reinstalling environment into docker image/in general

    ```bash
    pipenv install --keep-outdated
    ```

    This only works when the hash is correct. If the hash in the `Pipfile.lock` does not match the `Pipfile`'s hash, then a lock will run, and packages will get updates, unexpectedly. The hash of a Pipfile can be calculated using

    ```
    /usr/local/pipenv/bin/python -c "import pipenv.project as p;print(p.Project().calculate_pipfile_hash())"
    ```

    So a typical `Dockerfile` will contain

    ```dockerfile
    FROM vsiri/recipe:pipenv as pipenv
    # ...
    FROM dep_stage as pipenv_cache

    RUN apt-get update; \
        # Install build dependencies and runtime dependencies
        DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends libgdal-dev python3-dev g++

    # GDAL v2.1.3 from ppa:ubuntugis/ppa (stable)
    ENV CPLUS_INCLUDE_PATH=/usr/include/gdal \
        C_INCLUDE_PATH=/usr/include/gdal

    COPY Pipfile Pipfile.lock* /src/

    RUN cd /src; \
        numpy_version="$(python3 -c "import json; print(json.load(open('${PIPENV_PIPFILE}.lock', 'r'))['default']['numpy']['version'])" 2>/dev/null)"; \
        pipenv run pip install numpy${numpy_version}; \
        pipenv install --keep-outdated; \
        cp "${PIPENV_PIPFILE}".lock /venv; \
        rm -rf /var/lib/apt/lists/* /src/*
    ```

    Then in the main stage

    ```dockerfile
    COPY --from=pipenv_cache /venv /venv
    ```

    In the `docker-compose.yml` file:

    ```yaml
    # ...
        volumes:
          - type: volume
            source: venv
            target: /venv
    # ...
    volumes:
      venv:
        labels:
          com.vsi.just.clean_action: delete
          com.vsi.just.clean_setup: run example nopipenv true
          # clean_setup need to run the container and mount the volume to
          # repopulate the volume. In this case nopipenv is an entrypoint
          # command to not load the entrypoint, and true does nothing. So
          # basically this is a command to do nothing, just to mount the
          # empty volume which populates it with files from the image.
    ```

2. Adding a new package. Since pipenv often updates shit we don't want to, you can cut and paste only the pieces of the `Pipfile.lock` you want to update, and then update the hash (same as above). And now you have a good `Pipfile`/`Pipfile.lock` pair.

[[1](https://github.com/pypa/pipenv/pull/3304)] - Possible fix for the future of `pipenv`
