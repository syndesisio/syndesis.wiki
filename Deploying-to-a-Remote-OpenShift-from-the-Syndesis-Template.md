When you're lucky enough to have access to a managed OpenShift cluster then you can follow these instructions to deploy Syndesis (i.e. I have access to the RH dev cluster https://api.rh-idev.openshift.com). 

```
export mycluster=https://api.rh-idev.openshift.com
export mytoken=Grab it from the cmdline tools page: https://console.rh-idev.openshift.com/console/command-line
export myproject=kurt
```

```
oc login $mycluster --token=$mytoken
oc create project $myproject
# for some reason my new projects have some limits and quotas set on them so 
# let's delete those (note that if you freshly delete a project and recreate 
# it won't work, it must still be doing thing asynchronously)
oc delete limits resource-limits
oc delete quota compute-resources object-counts
# install Syndesis
oc create -f https://raw.githubusercontent.com/syndesisio/syndesis/master/install/syndesis.yml
oc create -f https://raw.githubusercontent.com/syndesisio/syndesis/master/install/support/serviceaccount-as-oauthclient-restricted.yml
# if you are on a different cluster, you may need to update the external 
# URL part (`b6ff.rh-idev.openshiftapps.com`) 
oc new-app syndesis \
    -p ROUTE_HOSTNAME=syndesis-$(oc project -q).b6ff.rh-idev.openshiftapps.com \
    -p OPENSHIFT_MASTER=$(oc whoami --show-server) \
    -p OPENSHIFT_PROJECT=$(oc project -q) \
    -p OPENSHIFT_OAUTH_CLIENT_SECRET=$(oc sa get-token syndesis-oauth-client) \
    -p SAR_PROJECT=$(oc project -q)
```

When the end of the install log looks like this, then you are good. There is some issues with k-native things not getting deployed bc I don't have admin rights, but as long as you don't use camel-k this will work ok.

```
    error: roles.rbac.authorization.k8s.io "syndesis-knative-reader" not found
    service "syndesis-dv" created
    deploymentconfig.apps.openshift.io "syndesis-dv" created
    service "todo" created
    route.route.openshift.io "todo" created
    imagestream.image.openshift.io "todo" created
    buildconfig.build.openshift.io "todo" created
    deploymentconfig.apps.openshift.io "todo" created
    role.rbac.authorization.k8s.io "syndesis-editor" created
    rolebinding.rbac.authorization.k8s.io "syndesis-server-editor" created
    role.rbac.authorization.k8s.io "syndesis-viewer" created
    rolebinding.rbac.authorization.k8s.io "syndesis-prometheus-viewer" created
    serviceaccount "syndesis-prometheus" created
    configmap "syndesis-prometheus-config" created
    service "syndesis-prometheus" created
    persistentvolumeclaim "syndesis-prometheus" created
    deploymentconfig.apps.openshift.io "syndesis-prometheus" created
    persistentvolumeclaim "syndesis-upgrade" created
    template.template.openshift.io "syndesis-upgrade" created
--> Failed
```
MEANS ALL OK..

## To give someone else admin rights on your namespace

If you want other people to use your backend you will need to add them as admin to your namespace. In the openshift console, go to your project/namespace and Other Resources, then Role Binding and click on edit YAML for  admin duplicate this and update it with the username you want to give access to
```
- apiGroup: rbac.authorization.k8s.io
    kind: User
    name: KurtStam
```