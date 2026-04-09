# Node.js Mail Sender

A simple Node.js application built with Express.js that provides a contact form and sends emails using Nodemailer.

## Features

- Contact form with fields: Name, Company, Email, Phone, Message
- Sends email via SMTP using Nodemailer
- Uses express-handlebars for server-side templating
- Displays success or error messages after form submission
- Serves static assets like CSS and fonts

## Technologies

- Node.js
- Express.js
- express-handlebars
- Nodemailer
- SMTP

## Installation

1. Clone the repository:

```bash
   git clone https://github.com/yourusername/your-repo-name.git
   cd your-repo-name
```

2. Install dependencies:

```bash
   npm install
```

3. Create a .env file in the root directory and add your SMTP configuration:

```bash
    SMTP_HOST=your_smtp_host
    SMTP_PORT=587
    SMTP_USER=your_email@example.com
    SMTP_PASS=your_email_password
    SMTP_SECURE=false
    MAIL_FROM="Your Name <your_email@example.com>"
    MAIL_TO=recipient@example.com
```

## Usage

Start the server:
```bash
    npm start
```

Open your browser and go to http://localhost:3000 to access the contact form.

**Notes**
- Make sure your SMTP credentials are correct.
- For development, you can use Ethereal Email to test sending emails without real delivery.
- Customize the email templates and styling as needed.
