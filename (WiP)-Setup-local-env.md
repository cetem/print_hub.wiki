# Install cups_printer command line
`$ find /user/share/ -name "CUPS-PDF*"  #=> /usr/share/cups/model/CUPS-PDF_opt.ppd`
`$ lpadmin -p Virtual_PDF_Printer -v cups-pdf:/ -E -P /usr/share/cups/model/CUPS-PDF_opt.ppd`