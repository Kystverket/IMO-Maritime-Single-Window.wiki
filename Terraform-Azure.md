# Infrastructure Deployment in Azure 

## Introduction

This guide explains how our Terraform and GitHub Actions setup works to deploy an environment for our application consisting of two container apps: a frontend and a backend. The setup is designed for dynamic configuration of deployment environment using terraform workspaces. 

## Prerequisites 

It is required that you have a seperate resource group to store the terraform states.

In Azure:
* **Resource group**: rg-imo-msw-terraform-common
  * **Storage account**: stimomswterraform
    * **Container**: tfstates

## Terraform Setup

### Variables, Local, and Backend Configuration

First
We start by defining the local variables and setting up the Terraform backend configuration. This includes specifying the Azure Resource Group and Storage Account used to store the Terraform state files. This has to be created manually in Azure before running the terraform files. 


