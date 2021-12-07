# Troubleshooting

When you do Web testing, there are a lot of moving parts, and Web testing with FitNesse is not different: FitNesse, FitSharp, the fixture, the browser driver and the browser all need to work in harmony to be able to run a test. 

## Common causes of issues
### Using pipes between FitNesse and FitSharp
To make Selenium based tests work, the communication between FitNesse and FitSharp needs to be based on http ports, and not on pipes. Unfortunately, by default FitNesse uses pipes (indicated with port 1). To change that, set the `SLIM_PORT` variable to a suitable value. A good option is `8475`, but you can take any range that has at least 10 consecutive ports available.

### Browser driver issues
The fixture expects that the relevant browser drives have been downloaded and are available in the Path. 