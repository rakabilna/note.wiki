## JMeter, Load testing

### Installation
#### Ubuntu/Debian

```
sudo apt-get install jmeter
```

#### OSX (Homebrew)
```
brew install jmeter
```

### Learning Resources
0. Get Started JMeter (http://jmeter.apache.org/usermanual/get-started.html)
1. Build Test Plan (http://jmeter.apache.org/usermanual/build-web-test-plan.html)
2. Component Reference (http://jmeter.apache.org/usermanual/component_reference.html)
3. Best Practice from JMeter (http://jmeter.apache.org/usermanual/best-practices.html)
4. Five Ways To Launch a JMeter Test without Using the JMeter GUI (https://blazemeter.com/blog/5-ways-launch-jmeter-test-without-using-jmeter-gui)
5. Load Testing with JMeter (https://www.digitalocean.com/community/tutorial_series/load-testing-with-apache-jmeter)
6. How to use a CSV file with JMeter (http://ivetetecedor.com/how-to-use-a-csv-file-with-jmeter/)
7. Load testing with JMeter (https://lincolnloop.com/blog/load-testing-jmeter-part-1-getting-started)
 
### QA (Stackexchange)
0. Performance tool for scripting HTTP requests dynamically (http://sqa.stackexchange.com/questions/12618/performance-tool-for-scripting-http-requests-dynamically)

### QA (Stackoverflow)
0. How to dynamic set cookie value in jmeter (http://stackoverflow.com/questions/7885843/how-to-dynamic-set-cookie-value-in-jmeter)
1. Running JMeter testplan in non GUI (http://stackoverflow.com/questions/22938793/running-jmeter-testplan-in-non-gui-mode)

### Best Practices
0. Understand your application flow.
1. Don't test your production server. Test your staging.
2. Don't use GUI test on actual test. Just use it on test development/debugging.

### Non GUI Load Testing
0. Using Apache Ant (http://www.programmerplanet.org/projects/jmeter-ant-task/)
1. Using Apache Maven (https://github.com/jmeter-maven-plugin/jmeter-maven-plugin)
2. Using Java code (http://stackoverflow.com/questions/19147235/how-to-create-and-run-apache-jmeter-test-scripts-from-a-java-program)
3. Using command line `jmeter -n -t test.jmx`

### Report File

Here's the sort explanation about jmeter report:
- Sampler, number of requests sent
- Avg, an arithmetic mean for all response (sum of all times/count)
- Min, Minimal response time (ms)
- Max, Maximum response time (ms)
- Error rate, percentage of failed tests
- Throughput, how many requests per seconds does your server handle
- KB/s - self explanatory
- Avg. Bytes, average response size

Visualizing JMeter .jtl Files Viewed as An .xsl Stylesheet (https://blazemeter.com/blog/visualize-jmeter-jtl-files-viewed-xsl-stylesheet)