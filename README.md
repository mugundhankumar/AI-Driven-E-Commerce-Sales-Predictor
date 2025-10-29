# AI-Driven Secure E-commerce Cloud Deployment (GL Style)

This package contains code, scripts, and configuration to deploy a simple e-commerce web application on an AWS EC2 instance, import and clean a sample dataset, run basic ML analytics, and enable encryption & HTTPS configuration guidance.

**Contents**
- `cloudformation/` - AWS CloudFormation template to create an EC2 + Security Group + IAM role.
- `scripts/` - User-data script and helper scripts to bootstrap an Ubuntu EC2 instance.
- `app/` - Flask web app to serve a simple e-commerce landing page and CSV upload endpoint.
- `sql/` - SQL schema and sample import commands.
- `data/` - Small sample CSV dataset.
- `ml/` - Data cleaning, visualization and simple model training scripts.
- `docs/` - Step-by-step deployment and operational notes.

> Important: This package contains "infrastructure-as-code" and bootstrapping scripts for guidance and local use. You will still need an AWS account, proper IAM credentials, and to review security settings before running anything in production.
