# DIALPLAN
## App Pesonalizzara

NoOP(${LOOKUPPHONEBOOK('${CALLERID(num)}','office,home,mobile,phone','phonebook_id')})

Go to If

"${LOOKUPPHONEBOOK('${CALLERID(num)}','office,home,mobile,phone','phonebook_id')}"="3" // 3 ID phonebook blacklist
