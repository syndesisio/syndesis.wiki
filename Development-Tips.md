# Debugging the Runtime

In this scenario you want to debug the runtime (a running integration). There are two ways to do this.

## The Hard Way

Attach a debugger to an integration pod. Edit the ReplicationController of the Integration you want to debug
```
oc edit rc <rc-integration-name>
```
and add the `JAVA_DEBUG` flag
```
...
    spec:
      containers:
      - env:
        - name: LOADER_HOME
          value: ${JAVA_DATA_DIR}/syndesis/loader
        - name: JAVA_DEBUG
          value: "true"
...
```
To update code in a connector you will need to run
```
man clean install
```
in the connector project, then rebuild the `s2i` image
```
syndesis build -m s2i -c -f -i
```
and finally you will need to rebuild your integration (using the syndesis console)

## The Easy Way
