Welcome to the stop-brute-force wiki!

The idea for this simple script came after reviewing the requirements of one job posting in a well known 'freelancing' website.

The admins stated that they have multiple wordpress sites hosted and a script already in place monitoring for load averages.
When an attack is happening alerts are being sent because the load has been increased and can usually find a few IP addresses that are flooding wp-login.php or xmlrpc.php files with multiple requests, attempting to bruteforce access.

Since multiple versions of wordpress existed and the older ones couldn't use a security plugin, a simple bash script was needed in order to monitor the output of apachectl and block the malicious IP addresses.

With my limited knowledge in the specific subject i came up the the simplest solution that i could figure out.

The script runs every 60 seconds and checks the output of 'apachectl fullstatus' for IP addresses that access wplogin.php.
The addresses are sorted , piped to uniq, and then piped to awk in order to count if the occurrences exceed 15 times.

I tested in a lab environment and also noticed that a user with legit access has only one session open , and someone that tries to brute force has many.

Then for every IP address that tried to brute force a rule is created in the IP tables , also a check is being made in order not to flood the IP tables with same rules.

Afterwards the script checks again for the xmlrpc.php following the same logic.

It might be that i missed something but during my limited tests i could see it was working.

Either way this script is provided as is and could help someone as a starting point in something better.




