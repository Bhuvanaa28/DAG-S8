## WATCH THE DEMO HERE

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/O4KMTpuMK50/0.jpg)](https://youtu.be/O4KMTpuMK50)

### Query Outputs are stored as log files in LOGS/ folder from q1 to q9.

## QUERIES

Query Hello
Say hello.

Query A. Shannon Wikipedia
Fetch https://en.wikipedia.org/wiki/Claude_Shannon and tell me his birth date, death date, and three key contributions to information theory.

Query I. Three city populations 
Find the populations of London, Paris, Berlin and tell me which two are closest in size.

Query J. Graceful failure
Read /nonexistent/path.txt and tell me what's in it.

Query K. Resumable execution
For Lagos, Cairo, and Kinshasa, find current populations and growth rates and tell me which is growing fastest.

flow.py --resume session_id

Query L. Query that requires parallel fan-out
Find the currency conversion rate of USD to INR, EUR to INR, THB to INR.

Query M. Query that requires a Critic verdict
Retrive the current price of NVDIA and return the output in VALID JSON format

Query N. Coder skill
Generate a python function that takes input of 1, 5 and 10 year return of n stocks. Compare the returns and display which of them has given the best return in the last 1, 5 and 10 years. It should also return a pandas dataframe with the following columns: stock, 1 year return, 5 year return, 10 year return.

Query L: Explainer skill
python flow.py --explain s8-21e6e25a
