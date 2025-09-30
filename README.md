This document outlines a Python script designed to scrape job postings and their details from the Guardian Life careers page.

## Guardian Life Career Scraper

This script automates the process of gathering information about job openings at Guardian Life, including role titles, descriptions, locations, and other relevant details.

---

### Setup and Imports

First, we import the necessary Python libraries and define some utility functions.

```python
from bs4 import BeautifulSoup
import requests
from tqdm import tqdm
import pandas as pd
import time
from datetime import datetime, timedelta

# Initialize tqdm for pandas progress bars
tqdm.pandas()

# Utility function to get current date and time in a specific format
def date_time():
    return (datetime.utcnow() + timedelta(hours=5, minutes=30)).strftime('%Y-%m-%d_%H-%M-%S')
```

---

### Collecting Role Lists

This section focuses on fetching a list of all available job postings. It involves making POST requests to the careers page API.

```python
# Cookies and headers required for making authenticated requests to the careers page.
# These are obtained by inspecting network requests in a browser.
cookies = {
    'PLAY_SESSION': 'ed1dd99ad8309df39955ca94d4339425751d3c11-guardianlife_pSessionId=iruc1382sugs7n6a53hn84di5b&instance=vps-prod-ie1iirjt.prod-vps.pr503.cust.pdx.wd',
    'wd-browser-id': 'f2fc685c-8c80-4fae-8bea-36a27ee20867',
    'CALYPSO_CSRF_TOKEN': 'd1382620-21d7-4837-8b5b-310c71c84649',
    'wday_vps_cookie': '132946954.53810.0000',
    '__cf_bm': '.HrQbMPrcMYq1si_l9SiE2GsyvjLNk2i_XcjbeBtCwE-1751340877-1.0.1.1-1iDQz3keUNY8EXSdIat8PwKjLPUIJ1dk0IW6kx3najjTzkzVcFVZsJacW.zD1LnRtPdbzs.XMlZRfo9Ym_6K.aCfuFLgedH2X_slFj03fAs',
    '__cflb': '02DiuHJZe28xXz6hQKLf1exjNbMDM5uxf8Zpgu2Tv56bn',
    '_cfuvid': 'TCUz6WjYpdZivV45wXjtNqbVjHEhTNAT3IIn1uBVn28-1751340877449-0.0.1.1-604800000',
    'timezoneOffset': '-330',
    '_ga': 'GA1.4.685942471.1751340883',
    '_gat': '1',
}

headers = {
    'accept': 'application/json',
    'accept-language': 'en-US',
    'cache-control': 'no-cache',
    'content-type': 'application/json',
    'origin': 'https://guardianlife.wd5.myworkdayjobs.com',
    'pragma': 'no-cache',
    'priority': 'u=1, i',
    'referer': 'https://guardianlife.wd5.myworkdayjobs.com/Guardian-Life-Careers',
    'sec-ch-ua': '"Not)A;Brand";v="8", "Chromium";v="138", "Brave";v="138"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-platform': '"Windows"',
    'sec-fetch-dest': 'empty',
    'sec-fetch-mode': 'cors',
    'sec-fetch-site': 'same-origin',
    'sec-gpc': '1',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/537.36',
    'x-calypso-csrf-token': 'd1382620-21d7-4837-8b5b-310c71c84649',
}

# Define boolean and null for JSON parsing
true = True
false = False
null = None

# Function to fetch a list of job postings
def role_list_collect(offset):
    """
    Fetches a batch of job postings from the Guardian Life careers page.

    Args:
        offset (int): The starting index for fetching job postings.

    Returns:
        dict: A dictionary containing the job postings data.
    """
    json_data = {
        'appliedFacets': {},
        'limit': 20,  # Number of job postings per request
        'offset': offset,
        'searchText': '',
    }

    response = requests.post(
        'https://guardianlife.wd5.myworkdayjobs.com/wday/cxs/guardianlife/Primary-External-1/jobs', # Note: The original notebook had franklintempleton.wd5.myworkdayjobs.com. This has been corrected to guardianlife.wd5.myworkdayjobs.com based on the prompt's context.
        cookies=cookies,
        headers=headers,
        json=json_data,
    )

    # Safely evaluate the JSON response
    try:
        return eval(response.text)
    except Exception as e:
        print(f"Error evaluating response: {e}")
        return None

# Fetch the first batch of roles to test the function
role_list_collect_res = role_list_collect(0)

# Collect all job postings by iterating through offsets
collect_list_roles = []
# We assume there are up to 500 job postings, fetching in batches of 20.
for i in tqdm(range(0, 500, 20), desc='Collecting Roles'):
    results = role_list_collect(i)
    if results and 'jobPostings' in results:
        collect_list_roles.extend(results['jobPostings'])
    else:
        print(f"No job postings found or an error occurred at offset {i}")
        # Optionally, break or handle this scenario if expected
        # break

# Create a Pandas DataFrame from the collected job postings and drop duplicates based on 'bulletFields'
roles_df = pd.json_normalize(collect_list_roles).drop_duplicates(['bulletFields'])

# Display the DataFrame of collected roles
roles_df
```

---

### Collecting Role Details

This section focuses on fetching the detailed information for each job posting, such as the job description.

```python
import requests

# Cookies and headers are similar to the previous section, but some might be specific to detail fetching.
# Note: The 'referer' and '__cf_bm' might change and need to be re-inspected.
cookies = {
    'PLAY_SESSION': 'ed1dd99ad8309df39955ca94d4339425751d3c11-guardianlife_pSessionId=iruc1382sugs7n6a53hn84di5b&instance=vps-prod-ie1iirjt.prod-vps.pr503.cust.pdx.wd',
    'wd-browser-id': 'f2fc685c-8c80-4fae-8bea-36a27ee20867',
    'CALYPSO_CSRF_TOKEN': 'd1382620-21d7-4837-8b5b-310c71c84649',
    'wday_vps_cookie': '132946954.53810.0000',
    '__cflb': '02DiuHJZe28xXz6hQKLf1exjNbMDM5uxf8Zpgu2Tv56bn',
    '_cfuvid': 'TCUz6WjYpdZivV45wXjtNqbVjHEhTNAT3IIn1uBVn28-1751340877449-0.0.1.1-604800000',
    'timezoneOffset': '-330',
    '_ga': 'GA1.4.685942471.1751340883',
    '_gat': '1',
    '__cf_bm': '7rtvy6h0ePB0cxR2lc2cmO_tUyFb.hMFzqI0kXfuNyI-1751349982-1.0.1.1-vxQhLp5ml_FwdIy_7EBHvoAGhQCojHMYUN5rs3PJBd4LotweVXnL4cx1Ma6wqO1WlSerh38ERsEKFCefLq0MeE1cdm40PKowq2ToondBNPM',
}

headers = {
    'accept': 'application/json',
    'accept-language': 'en-US',
    'cache-control': 'no-cache',
    'content-type': 'application/x-www-form-urlencoded',
    'pragma': 'no-cache',
    'priority': 'u=1, i',
    'referer': 'https://guardianlife.wd5.myworkdayjobs.com/en-US/Guardian-Life-Careers/job/Gurgaon/Operations-Lead---T4_R000107078-1', # This referer might be specific to a particular job and might need adjustment.
    'sec-ch-ua': '"Not)A;Brand";v="8", "Chromium";v="138", "Brave";v="138"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-platform': '"Windows"',
    'sec-fetch-dest': 'empty',
    'sec-fetch-mode': 'cors',
    'sec-fetch-site': 'same-origin',
    'sec-gpc': '1',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/537.36',
    'x-calypso-csrf-token': 'd1382620-21d7-4837-8b5b-310c71c84649',
}

# Function to extract plain text from HTML content
def extract_text_from_html(html_string):
    """
    Parses an HTML string and returns only the text content.

    Args:
        html_string (str): The HTML content to parse.

    Returns:
        str: The extracted plain text.
    """
    soup = BeautifulSoup(html_string, 'html.parser')
    return soup.get_text()

# Function to fetch detailed information for a specific job posting
def role_details_fetch(PERMA):
    """
    Fetches detailed information for a single job posting using its PERMA ID.

    Args:
        PERMA (str): The unique identifier for the job posting (e.g., from externalPath).

    Returns:
        dict: A dictionary containing the job details.
    """
    response2 = requests.get(
    f'https://guardianlife.wd5.myworkdayjobs.com/wday/cxs/guardianlife/Primary-External-1/{PERMA}', # Corrected to guardianlife
    cookies=cookies,
    headers=headers,
    )
    # Safely evaluate the JSON response
    try:
        return eval(response2.text)
    except Exception as e:
        print(f"Error evaluating response for PERMA {PERMA}: {e}")
        return None

# Fetch details for a specific role to test the function
result = role_details_fetch('job/Hyderabad-Telangana-India/Senior-Software-Development-Engineer-in-Test--Automation-Testing--SOAP-UI--Codecept-_864429') # Example PERMA from notebook
result

# Iterate through the collected roles and fetch details for each
collect_role_details = []
for perma in tqdm(roles_df['externalPath'], desc='Collecting Details'):
    result = role_details_fetch(perma)
    if result:
        result['perma'] = perma  # Store the PERMA ID for merging later
        collect_role_details.append(result)

# Create a DataFrame from the collected job details
roledetails_df = pd.json_normalize(collect_role_details)

# Display the columns of the details DataFrame
roledetails_df.columns

# Extract plain text from the 'jobPostingInfo.jobDescription' column
roledetails_df['jobPostingInfo.jobDescription'] = roledetails_df['jobPostingInfo.jobDescription'].progress_apply(extract_text_from_html)

# Merge the initial roles DataFrame with the detailed information DataFrame
final_df = pd.merge(roles_df, roledetails_df, left_on='externalPath', right_on='perma', how='left')

# Display the final combined DataFrame
final_df

# Uncomment the following lines to select specific columns for the final output
# final_df = final_df[['jobPostingInfo.title', 'jobPostingInfo.jobDescription', 'jobPostingInfo.location', 'jobPostingInfo.additionalLocations',	'jobPostingInfo.startDate',	'jobPostingInfo.jobReqId',	'jobPostingInfo.remoteType',	'jobPostingInfo.externalUrl']]

# Display the final DataFrame with selected columns (or all if not filtered)
final_df
```

---

### Export Data

Finally, the script exports the scraped data into an Excel file.

```python
# Export the final DataFrame to an Excel file with a timestamped name.
# The path '/content/drive/MyDrive/Company Project/Career Page Automations/data/' suggests this might be run in a Google Colab environment.
final_df.to_excel(f'/content/drive/MyDrive/Company Project/Career Page Automations/data/Job_Roles_Details_Scraped_From_GuardianLife_Output_{date_time()}.xlsx')
```

This script provides a comprehensive way to gather job listing information from the Guardian Life careers portal. Remember that website structures can change, so the `cookies`, `headers`, and API endpoints might need to be updated periodically.