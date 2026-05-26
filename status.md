# This file is here to record the current state of the application in AWS

## Researcher

We have to build this in stages because we need to create the ECR repo first

cd terraform
terraform apply -target=aws_ecr_repository.researcher -target=aws_iam_role.app_runner_role

cd ../../backend/researcher
uv run deploy

cd ../../terraform/4_researcher
terraform apply

I have turned off the scheduler
Change this in terraform.tfvars and run terraform apply again to turn it back on

## Database

I have destroyed the database

- terraform destroy

To rebuild it

- Run terrafprm apply
- Copy new AUROURA variables to .env
- Copy new AUROURA variables to /agents/terraform.tfvars
- Run backend init
  -- uv run run_migrations.py
  -- uv run seed_data.py
  -- uv run reset_db.py --with-test-data

# Agents

All agent lambdas deployed

## Frontend

This project requies the database and agent projects to be deployed first
It cannot be destroyed if they are not there
