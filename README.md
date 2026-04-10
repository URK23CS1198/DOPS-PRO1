# Crimson Player (Realtime Spotify Clone)

A highly polished, AAA-styled realtime music streaming application, styled with a Custom Liquid Glass Crimson Red aesthetic. 

## Features
- Full-stack music playback
- Real-time chatting and peer presence
- Administrative dashboard for creating Albums and Songs
- Immersive Glassmorphism UI tailored for sleek dark mode

## Tech Stack
- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Zustand, Radix UI, Socket.IO Client.
- **Backend**: Node.js, Express, MongoDB (Mongoose), Socket.IO, Clerk, Cloudinary.

## How to Run Locally
1. Clone the repository.
2. Ensure you have Node.js and MongoDB available.
3. Install dependencies:
   ```bash
   npm run build
   ```
4. Define your environment variables in both `backend/.env` and `frontend/.env`.
5. Run the application:
   ```bash
   npm start
   ```

## Docker Instructions
*Docker infrastructure is currently under development on the `feature/docker-setup` branch.*
Once complete, you will be able to run:
```bash
docker-compose up --build
```

## DevOps Pipeline Overview
- **CI/CD**: Workflows will enforce formatting, linting, and unit tests via GitHub Actions.
- **KubernetesDeploy**: Handled via minikube/EKS setups using Helm charts.
- **Infrastructure as Code**: Provisioned securely utilizing Ansible & Terraform.

## Screenshots
*(Add screenshots of your immersive Crimson Red UI here)*
