Example:

```
rule foundUPX {

	strings:
		$checkUPX0 = "UPX0"
		$checkUPX1 = "UPX1"
		$checkUPX2 = "thug.lyfe" nocase
	condition:
		any of them
```