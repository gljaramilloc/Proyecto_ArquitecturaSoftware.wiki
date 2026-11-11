## Deployment Architecture

[![Deployment Architecture — JeWeblryStore (GCP)](https://github.com/user-attachments/assets/73a093fe-e9ff-4cd7-9128-83382158df4c)](https://github.com/user-attachments/assets/73a093fe-e9ff-4cd7-9128-83382158df4c)

*Click the image to open it in full size.*

The **JeWeblryStore** platform is deployed on **Google Cloud Platform** behind a **single static IP** managed by an **Application Load Balancer** with a health check, which distributes incoming traffic across **2 e2-micro instances** (managed instance group) orchestrated with **Docker Swarm** (3 service replicas spread across the 2 nodes). Application data is persisted in **Cloud SQL (MySQL)** and files (jewel images and cheque PDFs) are stored in a **Cloud Storage bucket**, both shared by every replica. The application image is built by **GitHub Actions** on every push to `main` and published to **Docker Hub**, from where the instances pull it (CI/CD). The platform **consumes** a partner team's vehicle API (`/api/cars`) and **exposes** its own API to be consumed by another team through the load balancer's IP. The local development environment is reproduced with **docker-compose**.
