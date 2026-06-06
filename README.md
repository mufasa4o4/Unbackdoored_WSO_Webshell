# Unbackdoored_WSO_Webshell
A modified version of the WSO web shell with all backdoors and callback requests removed for safer use in authorized penetration testing environments.

## Why This Exists ##
While using the popular WSO web shell, I decided one day to dig into the source code and understand how it worked under the hood. What followed was several days of deobfuscating and analysing thousands of lines of heavily encoded code.
What I found was deeply concerning.
Buried within the code were hidden callback requests silently phoning home to the original authors' remote servers every time the shell was executed. Beyond that, digging further revealed several additional mini-backdoors scattered throughout the codebase — some of which were calling back to domains that were completely unclaimed, meaning anyone could have registered those domains and hijacked every unaudited installation of this shell in the wild.
For the full technical breakdown of what was found, how it was discovered, and what it means for the security community, read the full article here: [Backdooring the Backdoor](https://medium.com/@muf4sa/backdooring-the-backdoor-a609e989a91a)

## What Was Changed ##

* Removed all hidden cURL callback requests to third-party remote servers
* Removed all identified mini-backdoors throughout the codebase


## Important Notice ##
This tool is intended strictly for authorized penetration testing and security research only. Use of this tool against systems you do not have explicit permission to test is illegal and unethical. Always operate within the law and the scope of your engagement.

## Contributing ##
Found another backdoor or suspicious snippet? Open an issue or submit a pull request. The goal is to keep this as clean and transparent as possible for the security community.
