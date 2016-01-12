**Q: UserInfo has an empty Email property.**

A: There are several reasons why this property is empty:

* FieldUserValue in CSOM won't return Email.
* Earlier user field converter for SSOM had next line of code: `Email = userValue.User.Email`. But that line was removed due to high performance degradation: query worked slower in 5-7 times. 