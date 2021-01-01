If you want to configure `argXtract` to test for API calls that have not been provided in this repo, then you will need to:
* Create a vendor-specific folder.
* Create a `chipset-analyser.py` file.
* Provide mechanisms for `argXtract` to identify the API calls within disassembled code. This process is simple if the API calls are translated to `svc` instructions and less simple if they are normal function calls.
* Specify the argument structures within *argument defintion files*.