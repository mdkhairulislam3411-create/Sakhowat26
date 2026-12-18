ONLINE DOKAN — GitHub Pages + Blogger Admin Starter
===================================================

Domain: https://onlinedokan.asf.sale
GitHub account: Sakhowat26
Suggested repository: online-dokan

FILES
-----
index.html                  Customer-facing store website
CNAME                       GitHub Pages custom domain
blogger-admin-template.xml  Blogger admin panel theme
firestore.rules             Firestore access rules
storage.rules               Firebase Storage rules
README-BN.txt               Bengali setup guide

1) GITHUB PAGES
---------------
- Sign in to https://github.com/Sakhowat26
- Create a PUBLIC repository named: online-dokan
- Upload index.html and CNAME to the repository root.
- Settings > Pages > Deploy from a branch > main > /(root) > Save.
- In Settings > Pages > Custom domain, enter: onlinedokan.asf.sale
- If GitHub creates or updates CNAME automatically, keep its value as onlinedokan.asf.sale.

2) READY.BD DNS
---------------
In the DNS zone for asf.sale, add:
Type: CNAME
Host/Name: onlinedokan
Target/Value: sakhowat26.github.io
TTL: Auto or provider default

Do not add /online-dokan to the CNAME target.
Remove only conflicting records for the same host after checking them.
Do not change MX/TXT records used for email or domain verification.
The provider may display the host field differently; if unsure, share a screenshot
of the DNS editor before saving.

3) FIREBASE CONFIGURATION
-------------------------
Create a Firebase project. Enable Authentication (Email/Password), Firestore and Storage.
Copy your Firebase Web App config and replace the YOUR_... placeholders in BOTH:
- index.html
- blogger-admin-template.xml

Publish firestore.rules in Firestore > Rules and storage.rules in Storage > Rules.

4) ADMIN AUTHORIZATION
----------------------
- Create your admin user in Firebase Authentication.
- Copy that user's UID.
- In Firestore create collection: admins
- Create a document whose ID is exactly that UID.
- Add field role with string value admin.
- Never allow public users to create/write documents in admins.

5) BLOGGER ADMIN PANEL
----------------------
- Create a separate Blogger blog for the admin panel.
- Theme > Restore/Upload > upload blogger-admin-template.xml.
- After uploading, replace Firebase config placeholders in the XML before use.
- Log in with the Firebase admin email/password.
- The admin panel checks that admins/{UID} exists before showing dashboard.

6) PAYMENT NOTICE
-----------------
The checkout currently records the selected payment method (bKash, Nagad or COD).
It does NOT automatically collect or verify bKash/Nagad payments.
For live online payments, integrate an approved merchant gateway and verify payment
server-side. Never ask customers for PIN or OTP.

7) PRODUCTION CHECKLIST
-----------------------
This is a starter project, not a fully audited production store. Before taking real orders,
add server-side price verification, stock reservation, input validation, anti-spam/rate
limiting, privacy/return policies, delivery charges, and verified payment processing.
Do not use Firebase test mode.
