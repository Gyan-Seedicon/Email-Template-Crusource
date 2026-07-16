# Crusource Email Template Design System & Context

## 1. Design System & Coding Principles
* **Source UI**: Always reference [Employee_Onboarding_Template.html](file:///c:/Users/Gyan/Desktop/Email_Template_Crusource/Employee_Onboarding_Template.html) (or any other latest UI template specified by the user) for layout, table structures, and design choices.
* **Layout Structure**: 
  * White rounded card container (`border-radius: 16px`, border `1px solid #DDDDDD`) centered on a light-cream background (`#FFFAF5`).
  * Header logo (`Crusource`) redirects to `https://crusource.com`. The parallel `Login` text link redirects to `https://crusource.com/login`. Both are placed *inside* the top header of the card.
  * Centered narrow CTA buttons (`width: 260px`, border-radius `8px`, background `#FF7700`).
  * Centered footer links and company address (`Bangalore, Karnataka, India, 560011`) placed *outside* the card, with a permanent `32px` spacer row separating card and footer on all devices.
* **Global Typography (Inter)**: Use `Inter` font globally with fallbacks: `Inter, BlinkMacSystemFont, Segoe UI, Helvetica Neue, Arial, sans-serif`.

## 2. Active Templates
* **Company Onboarding**: [Company_Onboarding_Template.html](file:///c:/Users/Gyan/Desktop/Email_Template_Crusource/Company_Onboarding_Template.html)
  * *Trigger*: Sent when a new Company/Organization is successfully onboarded onto Crusource.
  * *CTA*: Center-aligned, narrow width button reading "Onboard your first customer".
  * *Disclaimer*: "This is an automated notification from Crusource. Please do not reply to this email."
* **Employee Onboarding**: [Employee_Onboarding_Template.html](file:///c:/Users/Gyan/Desktop/Email_Template_Crusource/Employee_Onboarding_Template.html)
  * *Trigger*: Sent when a new Employee is onboarded into a company on Crusource.
  * *CTA*: Center-aligned, narrow width button reading "Log In to Crusource".
  * *Tabular Grid*: A rounded-border 2-column table (`100%` width, border-radius `8px`, `#DDDDDD` border color) listing Login Email, Temporary Password, and Role.
  * *Disclaimer*: "Need to update your password? Use the change password link in your account settings after logging in."
* **Employee Offboarding**: [Employee_Offboarding_Template.html](file:///c:/Users/Gyan/Desktop/Email_Template_Crusource/Employee_Offboarding_Template.html)
  * *Trigger*: Sent when an employee is marked for offboarding from a company on Crusource.
  * *CTA*: Center-aligned, narrow width button reading "View Handover Checklist".
  * *Tabular Grid*: A rounded-border 2-column table (`100%` width, border-radius `8px`, `#DDDDDD` border color) listing Last Working Day, Notice Period, and Reporting Manager.
  * *Disclaimer*: "This is an automated notification from Crusource. Please do not reply to this email."
* **Password Reset**: [Password_Reset_Template.html](file:///c:/Users/Gyan/Desktop/Email_Template_Crusource/Password_Reset_Template.html)
  * *Trigger*: Sent when an administrator resets the password for a user.
  * *CTA*: Center-aligned, narrow width button reading "Log In to Crusource".
  * *Tabular Grid*: A rounded-border 2-column table (`100%` width, border-radius `8px`, `#DDDDDD` border color) listing Login Email and New Password.
  * *Disclaimer*: "This is an automated notification from Crusource. Please do not reply to this email."
* **Department Created**: [Department_Created_Template.html](file:///c:/Users/Gyan/Desktop/Email_Template_Crusource/Department_Created_Template.html)
  * *Trigger*: Sent when a new department is successfully created on Crusource.
  * *CTA*: Center-aligned, narrow width button reading "View Department".
  * *Tabular Grid*: A rounded-border 2-column table (`100%` width, border-radius `8px`, `#DDDDDD` border color) listing Department Name, Department Head, and Created By.
  * *Disclaimer*: "This is an automated notification from Crusource. Please do not reply to this email."
* **Announcement**: [Announcement_Template.html](file:///c:/Users/Gyan/Desktop/Email_Template_Crusource/Announcement_Template.html)
  * *Trigger*: Sent when a custom announcement or broadcast is shared with organization members.
  * *Callout Block*: Announcement content is wrapped inside an italicized quote box with a solid left border (`4px solid #FF7700`) and a soft tint background (`#FFF8F2`).
  * *CTA*: None (omitted).
  * *Disclaimer*: "This is an automated notification from Crusource. Please do not reply to this email."

## 3. Production Constraints & Developer Friendliness
* **Optimized Builder Tags**: Retain the exact nested table and inline CSS structures of the reference templates to ensure perfect compatibility with email clients (including Outlook desktop).
* **Mobile Optimization**: 
  * Templates must use fluid percentage widths (`100%`) for responsive resizing.
  * Reduce mobile headings (`.t24`) to `22px` font-size and body texts (`.t43, .t37, .t54, .t53, .t52`) to `14px` on phone viewports (max-width: 480px) using the head media query blocks.
* **Developer Friendly**: Write code with clean separation of paragraph sections and explicit inline properties so variables (`{{CompanyName}}`, `{{PortalURL}}`, etc.), CTA texts, and links are trivially easy to locate and replace.

## 4. Workflow for New Templates
* **Design Consistency**: When requested to build a new template:
  1. Replicate the structural framework (header, cards, button alignment, mobile media query overrides, Bangalore footer).
  2. Implement the new copy and placeholders.
  3. Save the template in the root directory using an easy-to-understand, descriptive file naming convention.
* **Header Redirection**:
  * Logo Link: "Crusource" points to `https://crusource.com`
  * Login Link: "Login" points to `https://crusource.com/login`
* **Footer Location**:
  * Centered office address: `Bangalore, Karnataka, India, 560011`
  * Support Link: Only show the "Contact Support" text link (pointing to `mailto:support@seedicon.com`). Remove "Unsubscribe" and "Privacy Policy" links.
