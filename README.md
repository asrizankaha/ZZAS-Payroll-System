[README.md](https://github.com/user-attachments/files/36257700/README.md)
# Payroll Payslip App

A single-page web app (`index.html`) for a payroll master list and PDF payslips.

- Choose a month and year, add or remove employees, edit earnings and deductions.
- Selecting an employee generates the PDF payslip automatically; there is also a "download all" PDF.
- Data is saved only in the browser (localStorage). Use **Export backup** / **Import backup** to keep a copy or move to another device.

## Publish on GitHub Pages
1. Create a new GitHub repository and upload `index.html` (and this README).
2. Go to **Settings -> Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
3. Open `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` after a minute or two.

GitHub Pages sites are public, so never put employee data in the repository.
Company name details (address, phone, manager name, logo) are in the code of `index.html`.
