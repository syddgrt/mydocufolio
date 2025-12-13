Here's a simple, step-by-step scenario.

The goal is to create an Nginx pod in the `default` namespace without using `kubectl`. We'll do this from our local terminal using `curl`, which is just a tool to send raw HTTP web requests.

---

## 🔧 Step 1: Get Your "Login" Token

You can't just talk to the API; you need to prove who you are. The easiest way is to "borrow" the credentials `kubectl` already uses.

1. **Get your API server's address:**
    
    Bash
    
    ```
    # This command finds the address of your cluster's "brain"
    APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
    echo $APISERVER
    # Output might be: https://123.45.67.89:6443
    ```
    
2. **Get your authentication token:**
    
    Bash
    
    ```
    # This command gets the "password" (a token) for your default service account
    TOKEN=$(kubectl create token default)
    ```
    

Now you have two variables: `$APISERVER` (the address) and `$TOKEN` (the password).

---

## 📝 Step 2: Write the "Menu Order" (The JSON)

You can't just say "give me Nginx." You have to write a specific "order" in JSON format (this is the same as your YAML file, just written as JSON).

Save this text in a file named `nginx-pod.json`:

JSON

```
{
  "apiVersion": "v1",
  "kind": "Pod",
  "metadata": {
    "name": "nginx-via-api"
  },
  "spec": {
    "containers": [
      {
        "name": "nginx",
        "image": "nginx:latest"
      }
    ]
  }
}
```

This JSON file is the **body** of our web request.

---

## 📞 Step 3: Make the API Call (The "Drive-Thru" Order)

Now you use `curl` to send this JSON file to the right API endpoint.

The endpoint for creating a pod is `POST /api/v1/namespaces/{namespace-name}/pods`.

Here is the full command:

Bash

```
curl --insecure \
     --request POST \
     --header "Authorization: Bearer $TOKEN" \
     --header "Content-Type: application/json" \
     --data "@nginx-pod.json" \
     "$APISERVER/api/v1/namespaces/default/pods"
```

### Breaking Down That Command:

- `curl --insecure`: Tells `curl` to trust the API server's certificate (just for this demo).
    
- `--request POST`: We are **POST**ing (creating) a new resource.
    
- `--header "Authorization: Bearer $TOKEN"`: This is our "password." We're showing our `TOKEN` to prove who we are.
    
- `--header "Content-Type: application/json"`: We're telling the "speaker" that we are ordering in the JSON language.
    
- `--data "@nginx-pod.json"`: This attaches the "menu order" (our JSON file) as the body of the request.
    
- `"$APISERVER/api/v1/namespaces/default/pods"`: This is the exact drive-thru window (URL) we are sending our order to.
    

### ✅ The Result

If it works, the API server will respond with a big JSON message confirming your pod was created, and if you immediately run `kubectl get pods`, you will see:

```
NAME              READY   STATUS    RESTARTS   AGE
nginx-via-api     1/1     Running   0          2s
```

You've just done _exactly_ what `kubectl apply -f ...` does, but by hand.

You'd almost **never** use the `curl` method I showed you. That was just to prove it's a real web server.

In the real world, you use the API (without `kubectl`) for **automation**—any time a _program_ or _script_ needs to talk to Kubernetes.

`kubectl` is for **humans**. The API is for **machines**.

Here are the most common scenarios.

## 1. 🤖 CI/CD Pipelines (The #1 Case)

This is the most common reason. When your pipeline (like GitHub Actions, GitLab, or Jenkins) deploys your app, it is **not** running `kubectl` commands.

Instead, the pipeline tool (like **ArgoCD** or **Flux**) has permission to talk to the API directly.

- **What it does:** It reads your new YAML file from Git.
    
- **How it uses the API:** It makes a `POST` or `PUT` API call to the `kube-apiserver` with the JSON version of your YAML.
    
- **Why?** It's faster, more reliable, and more secure than installing and running `kubectl` inside a pipeline runner.
    

## 2. 🧩 Building Custom Controllers (Operators)

This is the most powerful use case. You write a program (an "Operator") that _extends_ Kubernetes.

- **Scenario:** You want to create your own special resource, like `<kind: MyDatabase>`.
    
- **What it does:** You write a program in Python or Go that's always running in the cluster.
    
- **How it uses the API:**
    
    1. Your program **WATCHES** the API for any new `MyDatabase` objects.
        
    2. When a developer creates one, your program sees it.
        
    3. Your program then makes _its own_ API calls to create the _real_ things: a `StatefulSet`, a `Service`, and a `PersistentVolume`.
        
- **Why?** You've automated a complex, multi-step process into a single, simple YAML file for your developers. The [Prometheus Operator](https://prometheus-operator.dev/) is a famous example.
    

## 3. 🖥️ Custom Dashboards & Internal Tools

The official Kubernetes Dashboard is just one option. Many companies build their own simpler, internal portals.

- **Scenario:** You want to build a simple webpage for your company where a project manager can just click a "Deploy" button.
    
- **What it does:** You build a website (e.g., a simple Python Flask app).
    
- **How it uses the API:** When the PM clicks "Deploy," your website's backend code makes an API call to **CREATE** a new `Deployment` from a pre-defined template. It doesn't shell out to `kubectl`; it uses a **client library** (like the official [Kubernetes Python client](https://github.com/kubernetes-client/python)) to make the web request.
    

## 4. 📈 Monitoring & Alerting

Tools like **Prometheus** or **Grafana** need to get information _out_ of the cluster.

- **Scenario:** You want to show a graph of how many pods are in a "Pending" state.
    
- **How it uses the API:** Prometheus is configured to make a `GET` request to the API server's `/api/v1/pods` endpoint every 30 seconds. It parses the JSON response, counts the pods with `status: "Pending"`, and saves that number as a metric.
    
- **Why?** The API is the single source of truth for the entire cluster's state.
    

In all these cases, `kubectl` is just the human-friendly "translator." The real work is always done by **programs making API calls**.