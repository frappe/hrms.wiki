## Payroll Loans

ERPNext [has separated the loan module](https://github.com/frappe/erpnext/pull/35522) into a separate app [Frappe Lending](https://github.com/frappe/lending) in v15.

**How does this change affect you?**

From v15 onwards, loan management in payroll is a **soft dependency** in Frappe HR so you don't need to install this app if you are not using loans. In that case, this change won't affect you.

If you are using salary slip loans, then you need to install [Frappe Lending](https://github.com/frappe/lending) app on your site for loan integration with payroll after upgrading to v15.

## Email Notifications in Leave

This is a functional behaviour change in v15.

Until v14, leave notifications used to be sent to the employee's User ID. This forces users to create User IDs for every employee.
From v15 onwards, prefered email field from the employee master will be used for sending emails and other fields would be used as fallback emails.

Review the prefered email field if you have set it in the employee master. Now, the user ID field will only be considered if you don't have prefered email set in the employee record.
