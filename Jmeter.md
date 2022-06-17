#
cd C:\Jmeter\bin
jmeter -n -t C:\Jmeter\report\tranlsation.jmx -l C:\Jmeter\report\tranlsation.jtl

# Change JMeter properties
jmeter.save.saveservice.timestamp_format=yyyy/MM/dd HH:mm:ss.SSS

# Step1 : Run script and create report
jmeter -n -t C:\LoadTest\LoadPhase2.jmx -l C:\LoadPhase2\LoadPhase2.jtl

# Step2 : Convert report to html report
jmeter -g C:\LoadPhase2\LoadPhase2.jtl -o C:\LoadPhase2\report