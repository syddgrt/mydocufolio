ConfigMaps is a feature in kubernetes that allows assigning a key=value pair inside a yaml deployment yaml file

The main purpose is to **decouple configuration from your application's container image**. This allows you to build a single, portable image (like `my-app:v1.2`) and use it in different environments (dev, staging, production) just by applying a different ConfigMap.

You don't have to rebuild your image every time you need to change a database URL or a feature flag.


### 1. As Environment Variables

This is the most common use case for simple key-value settings. You can inject specific keys from a ConfigMap directly into a container as environment variables.

- **Use Case:** Your application (e.g., a Python, Node.js, or Java app) is written to read its settings from environment variables.
    
- **Example:** You store `DB_HOST=prod-db.example.com` in a ConfigMap. You tell your pod's YAML to inject this key, and your container sees an environment variable named `DB_HOST` with that value.

[[KubeCronJobs]]
