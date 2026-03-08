# Source Audit Checklist

- [ ] Page extends `DafCore\Component`
- [ ] Page pair exists (`Page.php` and `Page.view.php`)
- [ ] Controller route definition is correct
- [ ] No invented APIs or helpers are used
- [ ] Validation flow returns the expected bad-request response
- [ ] Database context usage matches local Daf patterns
- [ ] Forms use existing Daf form components
- [ ] Public page state is used where required
- [ ] Framework built-ins are not confused with application-level conventions
