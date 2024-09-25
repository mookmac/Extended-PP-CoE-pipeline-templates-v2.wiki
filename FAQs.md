### Q: Why publish build artifacts to the DevOps Artifact Feed instead of just using them within the deployment pipeline run?
### A: 
1. **Reusability:** Once artifacts are published, they can be reused across multiple pipeline runs, stages, or even different projects. This avoids the need to rebuild the same artifacts multiple times.
1. **Versioning and Traceability:** Artifacts in the feed are versioned, allowing you to track changes and roll back to previous versions if necessary. This is particularly useful for maintaining consistency across different environments. It also simplifies bugfix processes by allowing for easy deployment of prior versions to new environments.
1. **Storage and Accessibility:** Artifacts stored in the feed are easily accessible to other team members, and can be shared across projects and organisations. This is especially useful for a more mature organisation where you may be building reusable components (e.g. accelerators) outside of your project but want to be able to then include them in your project.
1. **Pipeline Efficiency:** By publishing artifacts, you can decouple the build and deployment stages. This means you can build once and deploy multiple times without needing to rebuild, which can save time and resources.

Further reading: 
* https://dev.to/n3wt0n/azure-artifacts-vs-build-artifacts-vs-pipeline-artifacts-difference-explained-1k24
* https://learn.microsoft.com/en-us/azure/devops/pipelines/artifacts/pipeline-artifacts?view=azure-devops