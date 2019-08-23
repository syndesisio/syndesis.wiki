When you're lucky enough to have access to a managed OpenShift cluster then you can follow these instructions to deploy Syndesis (i.e. I have access to the RH dev cluster https://api.rh-idev.openshift.com). 

```
My Cluster: https://api.rh-idev.openshift.com
My Token: Grab it from the cmdline tools page: https://console.rh-idev.openshift.com/console/command-line
My Project: kurt
```

1. `oc login https://api.rh-idev.openshift.com --token=<your secure token>`
2. `oc create project <your-project>`
3. `oc delete limits resource-limits` //for some reason my new projects have some limits and quotas set on them so let's delete those (note that if you delete a project and recreate it it won't work, it must still be doing thing asynchronously)
4. `oc delete quota compute-resources object-counts` 
5. `oc create -f https://raw.githubusercontent.com/syndesisio/syndesis/master/install/syndesis.yml`
6. `oc create -f https://raw.githubusercontent.com/syndesisio/syndesis/master/install/support/serviceaccount-as-oauthclient-restricted.yml`
7. 
```
oc new-app syndesis \
    -p ROUTE_HOSTNAME=syndesis-$(oc project -q).b6ff.rh-idev.openshiftapps.com \
    -p OPENSHIFT_MASTER=$(oc whoami --show-server) \
    -p OPENSHIFT_PROJECT=$(oc project -q) \
    -p OPENSHIFT_OAUTH_CLIENT_SECRET=$(oc sa get-token syndesis-oauth-client) \
    -p SAR_PROJECT=$(oc project -q)
```
