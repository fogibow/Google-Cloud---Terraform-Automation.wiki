Welcome to the Google-Cloud---Terraform-Automation wiki!

Automating the Deployment of Infrastructure Using Terraform

Initialize Terraform
Terraform uses a plugin-based architecture to support the numerous infrastructure and service providers available. Each "provider" is its own encapsulated binary distributed separately from Terraform itself. Initialize Terraform by setting Google as the provider.

To create a new file, click File > New File.

Name the new file provider.tf, and then open it.

Copy the code into provider.tf:

provider "google" {}

Create mynetwork and its resources
Create the auto mode network mynetwork along with its firewall rule and two VM instances (mynet_us_vm and mynet_eu_vm).

Configure mynetwork
Create a new configuration, and define mynetwork.

To create a new file, click File > New File.

Name the new file mynetwork.tf, and then open it.

--> Scroll down to Refer the mynetwork.tf 

Configure the firewall rule
Define a firewall rule to allow HTTP, SSH, RDP, and ICMP traffic on mynetwork.

--> Scroll down to Refer the mynetwork.tf 

Configure the VM instance
Define the VM instances by creating a VM instance module. A module is a reusable configuration inside a folder:

--> Scroll down to Refer the main.tf

It's time to apply the mynetwork configuration.

To rewrite the Terraform configuration files to a canonical format and style, run the following command:

terraform fmt

To initialize Terraform, run the following command:

terraform init

To create an execution plan, run the following command:

terraform plan

The output should look like this : 
...
Plan: 4 to add, 0 to change, 0 to destroy.
...

To apply the desired changes, run the following command:

terraform apply

To confirm the planned actions, type:

yes

The output should look like this:
...
Apply complete! Resources: 4 added, 0 changed, 0 destroyed.

--------------------------------------------------------------------------------------------------------------

Reference tf files
------------------

Provider.tf

provider "google" {}

mynetwork.tf

# Create the mynetwork network
resource "google_compute_network" "mynetwork" {
name                    = "mynetwork"
auto_create_subnetworks = true
}

# Add a firewall rule to allow HTTP, SSH, RDP, and ICMP traffic on mynetwork
resource "google_compute_firewall" "mynetwork-allow-http-ssh-rdp-icmp" {
name = "mynetwork-allow-http-ssh-rdp-icmp"
network = google_compute_network.mynetwork.self_link
allow {
    protocol = "tcp"
    ports    = ["22", "80", "3389"]
    }
allow {
    protocol = "icmp"
    }
source_ranges = ["0.0.0.0/0"]
}

# Create the mynet-us-vm instance
module "mynet-us-vm" {
  source           = "./instance"
  instance_name    = "mynet-us-vm"
  instance_zone    = "us-central1-a"
  instance_network = google_compute_network.mynetwork.self_link
}
# Create the mynet-eu-vm" instance
module "mynet-eu-vm" {
  source           = "./instance"
  instance_name    = "mynet-eu-vm"
  instance_zone    = "europe-west1-d"
  instance_network = google_compute_network.mynetwork.self_link
}




main.tf
variable "instance_name" {}
variable "instance_zone" {}
variable "instance_type" {
  default = "n1-standard-1"
  }
variable "instance_network" {}
resource "google_compute_instance" "vm_instance" {
  name         = "${var.instance_name}"
  zone         = "${var.instance_zone}"
  machine_type = "${var.instance_type}"
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-9"
      }
  }
  network_interface {
    network = "${var.instance_network}"
    access_config {
      # Allocate a one-to-one NAT IP to the instance
    }
  }
}

