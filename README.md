# Automated Webhook to Email System using n8n

## Project Overview
This project demonstrates a foundational AI Automation workflow built using **n8n**. It acts as a digital receiver that captures incoming data via a Webhook and automatically triggers a customized email response using Gmail's SMTP server. This eliminates the need for manual email replies and ensures instant communication.

---

## 🛠 Tools & Technologies Used
* **n8n:** Workflow automation tool (Self-hosted/Local environment)
* **Node.js:** Runtime environment for n8n
* **Gmail SMTP:** Email delivery protocol
* **Google App Passwords:** Secure authentication method

---

## ⚙️ How It Works (The Logic Flow)
1.  **The Trigger (Webhook):** A Webhook node is set up to listen for incoming HTTP GET requests. In a real-world scenario, this could be a form submission or a payment confirmation.
2.  **The Action (Send Email):** Once the Webhook receives the signal, it passes the command to the 'Send Email' node.
3.  **The Delivery:** The Send Email node authenticates with Google's servers using an App Password and securely dispatches the pre-configured message to the target inbox.

---

## 📝 Step-by-Step Procedure (How I Built This)

### Phase 1: Local Environment Setup
* Installed **Node.js** on my local Windows machine.
* Installed **n8n** globally using the Node Package Manager (`npm install n8n -g`).
* Launched the n8n dashboard locally via `http://localhost:5678`.

### Phase 2: Workflow Configuration
* **Added a Webhook Node:** Configured the node to accept `GET` requests and copied the generated Test URL.
* **Simulated a Trigger:** Fired the Test URL in a separate browser tab to ensure the Webhook was actively listening and receiving data.
* **Added a Send Email Node:** Bypassed the complex OAuth2 setup by opting for direct SMTP configuration using a standard envelope node.

### Phase 3: SMTP Credentials & Security Setup
* Navigated to Google Account Security settings.
* Ensured 2-Step Verification was enabled.
* Generated a unique **16-character App Password** specifically for n8n.
* Configured the n8n SMTP credentials with:
    * **Host:** `smtp.gmail.com`
    * **Port:** `465`
    * **SSL/TLS:** Enabled
    * **Authentication:** Provided my Gmail address and the generated App Password.

### Phase 4: Execution & Testing
* Drafted a custom subject line and email body within the n8n node settings.
* Executed the workflow step.
* Successfully received the automated email in the target inbox, confirming the end-to-end connection.

---

## 📸 Workflow Screenshot
> *Pro-Tip: Replace this section with an actual screenshot of your n8n workflow canvas to visually demonstrate your logic building skills.*
![n8n Workflow](link-to-your-screenshot-image.png)

---
*This project is part of my journey to becoming a specialized ML/AI & Automation Engineer.*
