## Consider a bank ATM that allows users to access bank account balances. What measures can the ATM incorporate to cover the principles of the CIA triad?
* Confidentiality implement encryption protocols such as account balances and user credentials.
* Ensure that only duly authorized people can view account balances, e.g. via pin.
* Integrity implement validation checks to verify the integrity of data received from the bank's servers, preventing unauthorized modifications or tampering during transmission.
* Record transactions and interactions carried out with the ATM, including account balance queries, to detect and prevent unauthorized changes or changes to account balances.
* Use secure communication protocols, such as HTTPS, to transmit data between the ATM and bank servers, reducing the risk of data tampering or interception.
* Implement redundant systems and fail over mechanisms to ensure continuous availability of ATM services, even in the event of hardware failures or network outages.
* Perform regular maintenance and software updates to keep the ATM's operating system and security software up to date, reducing the risk of downtime due to security vulnerabilities or system errors.
* Monitoring and alerts, it is necessary to monitor ATM performance and availability in real time and configure alert mechanisms to notify administrators of any issues or service interruptions.
## Name three best practices that support the CIA triad.
The three best practices are confidentiality, integrity and availability, that is, it is a typical security structure designed to guide information security policies within an organization.
1. Confidentiality prevents unauthorized disclosure,that is, information confidentiality refers to the ,protection of information against disclosure to unauthorized ,parties.
    * Essential points for maintaining confidentiality:
      * Social engineering provides guidelines for training and awareness, defining separation of functions at the tactical level, enforcing policies, and conducting vulnerability assessments.
      * Media reuse: appropriate hygiene strategies.
      * Espionage: Using encryption and keeping confidential information off the network with appropriate access controls.
2. Integrity detects information modifications, i.e. information integrity, shows protection of confidential information against modifications by unauthorized parties.
* Essential points for maintaining confidentiality:
Implement encryption using integrity-based algorithms, do not allow intentional or malicious modifications (message digest, MAC, digital signatures).
3. Availability provides timely and reliable access to resources, availability of information means ensuring that all necessary or intended parties can access information when necessary.
## What are the three stages of the risk management life cycle? What is each stage’s main goal or objective?
The three stages of risk management are risk assessment, risk analysis and risk mitigation/response
and the main goal or objective of each stage is:
1. Risk assessment:
Categorize, classify and evaluate assets, in addition to identifying threats and vulnerabilities.
Thus, the risks corresponding to the parameters identified for a given period are considered and must be reassessed periodically. Managing risks is an ongoing process. The following processes are part of a risk assessment defined in accordance with NIST 800-30 (National Institute of Standards and Technology).
* System characterization
* Threat identification
* Vulnerability identification
* Control analysis
* Probability determination
* Impact analysis
* Risk determination
* Control recommendation
* Documentation of results
2. Risk analysis:
Risk can be analyzed in two qualitative and quantitative ways:
* Qualitative analysis is subjective and abstract and uses words such as “high”, “medium”, “low” to describe the probability and severity of the impact of a threat that exposes a vulnerability.
* Quantitative analysis is objective and based on numbers, involving calculations to determine a monetary value associated with each risk element. They are essential to carry out a cost/benefit analysis
    * Key information required for risk analysis includes:
         * AV: Asset value
         * FE: Exposure factor
         * ARO: Annual rate of occurrence
         * SLE = Single Loss Expectancy = AV * EF
         * Annual loss expectation = SLE * ARO
         * Risk value = probability * impact (Probability is the probability of the threat materializing and impacting the extent of the damage).
3. Risk mitigation
There are three acceptable ways to mitigate risks:
Reduce
transfer
To accept
Organizations need to monitor risks. How an organization decides to mitigate business risks will be the basis for security policy and management.