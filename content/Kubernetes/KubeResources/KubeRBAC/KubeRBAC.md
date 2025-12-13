
RBAC in kubernetes is different from cloud services, we do not assign generic "roles" to users, instead, we assign certificates, a user has to have a certificate that is "signed" by kubernetes Certificate Authority

Úser and groups are managed externally, through mechanism such as client certs signed by CA or tokens from external sources. These externeal sources provide the necessary credentials to auth users and authorize access to cluter resources

That is called the AuthZ (authorization) part

The other part of RBAC in kubernetes is "rolebinding" in

## 🎯 The Two Types of RBAC Roles

|Role Type|Scope|Used For...|Binding Object|
|---|---|---|---|
|**`Role`**|**Namespaced** (Specific to one project or team)|Granting permissions to resources **inside a single Namespace** (like pods, deployments, configmaps).|**`RoleBinding`**|
|**`ClusterRole`**|**Cluster-Scoped** (Applies everywhere)|Granting permissions to: 1) **Cluster-wide resources** (like nodes, persistent volumes, users); 2) Resources across **all** namespaces; or 3) Non-resource endpoints (like `/healthz`).|**`ClusterRoleBinding`**|

Export to Sheets

---

## 🎭 Common Built-in Roles

Kubernetes comes with several default `ClusterRoles` that are very useful for quickly assigning common permission sets to human users or automation tools. You can use these roles directly with a `RoleBinding` or `ClusterRoleBinding`.

|Built-in `ClusterRole`|Description (What it allows the user to do)|Use Case|
|---|---|---|
|**`cluster-admin`**|**Superuser access.** Allows all actions (`*` verb) on all resources (`*` resource) everywhere.|Cluster administrators and emergency access only.|
|**`admin`**|Provides full read/write access to **most** resources _within a namespace_. Can grant permissions (create `RoleBindings`) but cannot manage the namespace itself.|Namespace administrators or team leads.|
|**`edit`**|Allows read/write access to **most** resources _within a namespace_. Cannot view or modify Roles/RoleBindings.|Developers deploying and managing their own applications.|
|**`view`**|Provides **read-only** access to non-sensitive resources _within a namespace_. Cannot view Secrets, Roles, or RoleBindings.|Monitoring tools or users who only need to check the status of applications.|

Export to Sheets

---

### How the Binding Works

The **Binding** object (either `RoleBinding` or `ClusterRoleBinding`) is the "glue" that connects the permissions to the identity.

- **To a User:** If you want "Dave" to manage the database in the `staging` namespace:
    
    1. Create a **`Role`** in `staging` called `db-manager`.
        
    2. Create a **`RoleBinding`** in `staging` that links the user **"dave"** to the `db-manager` role.
        
- **To an Application (ServiceAccount):** If you want your CI/CD tool to deploy apps across the entire cluster:
    
    1. Use the **`edit`** built-in `ClusterRole`.
        
    2. Create a **`ClusterRoleBinding`** that links the CI/CD ServiceAccount to the **`edit`** `ClusterRole`.


Kubernetes RBAC

ClusterRole and ClusterRoleBindings

ClusterRole is non namespaced allows us to set permissions on resources accross ALL namespaces


Creating a superuser (sudo)

`kubectl create clusterrole cluster-superhero --verb='*' --resource='*'
above creates the superuser role

`kubectl create clusterrolebinding cluster-superhero --clusterrole=cluster-superhero --group=cluster-superheroes`
above creates a role binding to a group

`kubectl get clusterrolebindings -o wide | egrep 'Name|^cluster-'
above checks by filtering if the user that has the superuser role is available

`kubectl auth can-i '*' '*' --as-group="cluster-superheroes" --as="batman"

`kubectl auth can-i '*' '*' --as-group="cluster-superheroes" --as="wonderwoman"

`kubectl auth can-i '*' '*' --as-group="cluster-superheroes" --as="superman"
above assigns all those users to a group of cluster-superheroes



[[Certificate Authority (CA)]]
