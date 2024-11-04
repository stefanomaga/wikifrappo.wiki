# MAC Address

What is a regular expression for a MAC Address?

> The standard (IEEE 802) format for printing MAC-48 addresses in human-friendly form is six groups of two hexadecimal digits, separated by hyphens `-` or colons `:`.

`^([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})$`
