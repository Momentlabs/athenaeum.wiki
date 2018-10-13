## Startup

The jupyter docker stacks [git](https://github.com/jupyter/docker-stacks)[gocs](https://jupyter-docker-stacks.readthedocs.io/en/latest/index.html)  project is a good place to start for looking at how to spin up noteobok servers.

From the [base notebook](https://github.com/jupyter/docker-stacks/tree/master/base-notebook) the container truncated Dockerfile shows this

```Dockerfile
USER root

EXPOSE 8888
WORKDIR $HOME

# Configure container startup
ENTRYPOINT ["tini", "-g", "--"]
CMD ["start-notebook.sh"]

# Add local files as late as possible to avoid cache busting
COPY start.sh /usr/local/bin/
COPY start-notebook.sh /usr/local/bin/
COPY start-singleuser.sh /usr/local/bin/
COPY jupyter_notebook_config.py /etc/jupyter/
RUN fix-permissions /etc/jupyter/

# Switch back to jovyan to avoid accidental container runs as root
USER $NB_UID
```

The good parts of `startnotebook.sh` look like

```bash
if [[ ! -z "${JUPYTERHUB_API_TOKEN}" ]]; then
  # launched by JupyterHub, use single-user entrypoint
  exec /usr/local/bin/start-singleuser.sh $*
else
  if [[ ! -z "${JUPYTER_ENABLE_LAB}" ]]; then
    . /usr/local/bin/start.sh jupyter lab $*
  else
    . /usr/local/bin/start.sh jupyter notebook $*
  fi
fi
```

`start-singleuser.sh` does some checking but ultimately 

```
. /usr/local/bin/shart.sh $NOTEBOOK_BIN $NOTEBOOK_ARGS $@
```
setting `NOTEBOOK_BIN` to either `jupyter labhub` or `jupyter-singleuser`.  The former is chosen when `JUPYTER_ENABLE_LAB` is set. So for many/most installations we get the latter. 
Note the dot(.) executing the command in the shell.

Finally `start.sh` does a bunch of house cleaning, and supports a start-up directory to run files at notebook startup. This is located in `/usr/local/bin/start-notebook.d`. This could potentially get mounted for special processing as necessary.

This corresponds to what you see in practice with a ps producing:

```bash
$ ps -efw
jovyan       5     1  0 Oct11 ?        00:00:03 /opt/conda/bin/python /opt/conda/bin/jupyterhub-singleuser --ip=0.0.0.0
```
Also from the logs:

```bash
2018-09-14 12:10:48.000 PDT /usr/local/bin/start-singleuser.sh: ignoring /usr/local/bin/start-notebook.d/*
2018-09-14 12:10:49.000 PDT Container must be run with group "root" to update passwd file
2018-09-14 12:10:49.000 PDT Executing the command: jupyterhub-singleuser --ip=0.0.0.0
```

### KubeSpawner

It's not completely clear yet how `KubeSpawner` modifies this if you set up the CMD parameter. I would guess it simply sets the CMD/ARGS in the kube pod manifest. In which case you'd move entirely past all of this. It might work simple to set up the ENV variables as described above and keep all of this Jupyter machinery in place.

## Config
```bash
