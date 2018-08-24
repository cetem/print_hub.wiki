# Install cups
`install¹ cups cups-pdf libcups-dev`
###### ¹ Base system install command (apt, pacman, yum...)

# Add user to cups group
`usermod -a -G lpadmin $(whoami)`
### restart cups

# Install cups_printer command line

#### Locate ppd cups-pdf file
```
find /user/share/ -name "CUPS-PDF*"
#=> /usr/share/cups/model/CUPS-PDF_opt.ppd  # Arch
#=> /usr/share/ppd/cups-pdf/CUPS-PDF.ppd    # Debian
```
#### Install the virtual pdf printer
`lpadmin -p Virtual_PDF_Printer -v cups-pdf:/ -E -P /usr/share/cups/model/CUPS-PDF_opt.ppd`