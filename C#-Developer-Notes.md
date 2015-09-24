This section would contain list of coding patterns to be utilised to make the most of the .Net platform

1. **Dictionary**

>
>The dictionary is a special collection which allows the keying by value.
>Configuration data that are reference with multiple keys (e.g. product/benefit/state/...) would be ideal     candidates
>to be stored in a dictionary.
>
>_As a result accessing a particular setting could be coded as follows:_
>
>`ConfigData[product][benefit][state]['STDY'].value `
>
>_to refer to the stamp duty value for a specific product, benefit and state._
>