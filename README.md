# HRMS Organisation

An Expo / React Native HRMS prototype for browser, iOS, and Android. The interface uses an HRMS brand mark rather than a company logo.

## Run

```sh
npm install
npm run web
```

Use the Expo CLI to run `npm start` for native devices.

## Demo sign-in

- Super Admin: `rahul@gmail.com` / `rahul123!`
- Admin: `nithya@northstar.com` / `nithya123!`
- Second Admin: `kushal@northstar.com` / `kushal123!`

There is no employee sign-in or self-registration. Admin accounts are created by the Super Admin. Existing demo email addresses are retained; newly created or changed Employee/Admin email addresses must end in `@gmail.com`.

## Included workflows

- Role-specific dashboards and navigation for Super Admin and Admin.
- Super Admin employee/Admin account editing, deactivation, reactivation, and confirmed permanent deletion of account data.
- Super Admin admin-account management, team assignment, admin leave and emergency-leave tracking, admin salary/payment status, and employee oversight.
- Super Admin assigns Attendance, Payroll, and optional view-only Loan modules to each admin; employees can be assigned to multiple admins, and each admin only sees assigned employees in permitted modules. Admin navigation includes Dashboard and the holiday calendar, without personal profile or salary pages.
- Super Admin can manually edit employee and admin punch, break, lunch, leave, and extra-leave attendance records. Attendance-enabled admins can edit only their assigned employees. Casual Leave is excluded from extra-leave totals.
- Employee payroll with ESI and PF deductions, extra-leave deductions, calculated net salary, payment status, and PDF payslip generation/sharing.
- Monthly attendance PDF reports for the Super Admin and attendance-enabled admins, limited to the admin's assigned employees.
- Payroll-enabled admins can edit assigned employee salary components and submit changes for Super Admin review. Requests do not change payroll or payment status until approved; only the Super Admin can approve changes, process salaries, or issue/edit loans.
- New employee/admin profiles receive sample PF/ESI deductions based on salary. The Super Admin can edit these values; they are demonstration defaults, not statutory payroll guidance.
- Super Admin employee Excel import with header recognition, validation, duplicate detection, preview, and confirmation; export and import-template downloads.
- Super Admin-managed government, public, company, and festival holidays; Admins can view assigned holidays.
- Account and payroll actions are recorded in the workspace audit log.
- Alerts, validation feedback, action confirmations, and success messages use responsive in-app dialogs; deleting an account also removes its identifying audit entries.

## Loans and salary payments

Only the Super Admin can record loans issued in person to employees or admins, edit loan terms, permanently delete loan records, and track payroll repayments. Deleting a loan removes its repayment history and future deductions while preserving salary records. Monthly installments are capped at the outstanding balance and are deducted when payroll is marked paid. Employee and admin salary records support NEFT, UPI, and cash payment details; NEFT profile details can be edited from payroll and saved to the corresponding profile.

## Prototype boundary

This is a client-side demonstration with seed data. Browser workspace changes are saved in local storage on that browser; native-app data is in memory and is lost when the app restarts. Data is not shared across devices. Employee Excel import and export are currently available in the web app. NEFT and UPI transfers are not initiated; the app records details after the Super Admin completes the transfer externally. The app has no backend, secure credential delivery, or server-enforced authorization; demo credentials are visible in this source. Do not use it with real employee or payroll information. A production HRMS needs secured backend storage, server-side role and team authorization, encrypted credentials, and payroll rules configured for the organisation.
