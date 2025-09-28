# Oracle

To ensure that costs fit within the "Free tier", please refer to the following links:

https://www.oracle.com/nz/cloud/free/

https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm

## Network Setup

## Virtual Cloud Network - VCN

In free tier, there is a limit of **2** VCNs. Go to this [link](https://cloud.oracle.com/networking/vcns?region=ap-sydney-1) to create one. 

<details>
  <summary>Expand</summary>

  <img width="800" alt="Screenshot 2025-06-17 at 12 56 02 AM" src="https://github.com/user-attachments/assets/cc250a24-d799-49f2-a17b-73eda7761a47" />
</details>

### Subnet

After creating a VCN, you will need to create a subnet. You can find it on the following page: 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/06c52736-e82a-42ba-a2c0-57580374047b" />

You only need to configure the name and IPv4 CIDR block, the rest can be left as default:

<details>
  <summary>Expand</summary>
  <img width="800" alt="Screenshot 2025-06-17 at 1 04 42 AM" src="https://github.com/user-attachments/assets/7e5c724b-7078-4663-adf9-071c56fe477e" />
</details>

## Create a Compute

### Connecting Compute to Internet

> [!NOTE]
> This step requires further steps for best security, by default this method creates an entry point to 0.0.0.0/0 which allows access from anywhere, resulting in a network weak point. 

By default security rules, the compute doesn't have access to the internet, and neither can you connect to it. 

For an easier way to enable this, you can look at the following image below (it is in the Network tab of the instance):

<details>
  <summary>Expand</summary>
  <img width="800" alt="Screenshot 2025-06-20 at 11 08 40 PM" src="https://github.com/user-attachments/assets/833f9fc2-ef69-45e1-a372-9279668e7b30" />

  You will then need to enable the HTTPs port (443) within the Security tab of the VNC's Subnet. 

  <img width="800" alt="Screenshot 2025-06-20 at 11 10 42 PM" src="https://github.com/user-attachments/assets/38ab5a2b-4001-4924-98b5-d654411a1425" />

  <img width="800" alt="Screenshot 2025-06-20 at 11 10 58 PM" src="https://github.com/user-attachments/assets/e3a21938-8ce7-403c-9b81-6e3446329d7b" />

  To enable HTTPS:

  <img width="800" alt="image" src="https://github.com/user-attachments/assets/ec26d5d1-440d-4d62-a86d-4d93a30c1518" />

</details>
