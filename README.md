# Ex.No.6 – AI-Assisted Programming and Debugging Using Multiple AI Tools

# Name: Minhaj Ahamed J 
# Register Number: 212225230171 
# Date: 07-12-2026

## AIM

To develop and implement a Python-based application that integrates with multiple external APIs, retrieves and compares information, applies AI-assisted programming techniques, and generates meaningful insights using multiple AI tools.

## TOOLS / TECHNOLOGIES USED

1. ChatGPT
2. Google Gemini
3. Python 3
4. Visual Studio Code
5. Open Library API
6. Gutendex API
7. Python urllib library
8. Python unittest framework

## INTRODUCTION

AI-assisted programming uses artificial intelligence tools to support software development activities such as code generation, debugging, optimization, testing and documentation.

Multiple AI tools can provide different programming approaches to the same problem. Comparing their outputs helps developers identify improvements and select suitable implementation strategies.

In this experiment, a Multi-API Book Discovery and Information Comparison System is developed using Python.

The application communicates with two independent book information services, collects their responses, compares the available information and produces a structured report.

ChatGPT and Google Gemini are used as AI programming assistants to analyse implementation strategies, identify possible errors and suggest improvements.

## SELECTED APPLICATION

**Project Title: AI-Assisted Multi-API Book Discovery and Information Comparison System**

### Problem Statement

Book information is distributed across multiple online platforms. A user searching for a particular book may receive different information depending on the source.

Manually checking several websites takes time and makes comparison difficult.

An automated application is therefore required to collect information from multiple APIs, organize the responses, identify common results and generate useful observations.

### Proposed Solution

The proposed system uses:

- Open Library API to retrieve book titles, authors and publication information.
- Gutendex API to retrieve book information and download statistics for Project Gutenberg titles.
- Python to communicate with the APIs and process their JSON responses.
- ChatGPT and Gemini to analyse the development approach and review generated insights.

**Important:** The application compares catalog information. It does not assume that a book missing from one API is unavailable everywhere.

## 1. PERSONA PATTERN PROMPT

**Prompt:**

Act as an experienced Python developer and API integration specialist. Develop a book information comparison application that connects to two public APIs, retrieves book details, processes JSON responses and generates a structured comparison report. Use modular functions, proper exception handling, meaningful variable names and readable code.

**Purpose:**

The persona pattern assigns a specific professional role to the AI tool. This helps establish the expected technical approach and quality of the generated program.

## 2. PROBLEM ANALYSIS AND SYSTEM DESIGN

### Input

The application accepts a book title or keyword from the user.

### Processing

1. Validate the search keyword.
2. Send a request to the Open Library API.
3. Send another request to the Gutendex API.
4. Retrieve JSON responses.
5. Extract relevant book information.
6. Normalize titles and author names.
7. Identify matching book records.
8. Calculate the number of results from each source.
9. Generate a comparison report.

### Output

The application displays:

- Book titles.
- Authors.
- Publication years, when available.
- Download counts, when available.
- Matching records.
- Source-specific records.
- Summary observations.

### System Architecture

```text
              USER INPUT
                  |
                  v
          SEARCH KEYWORD
                  |
                  v
          PYTHON APPLICATION
                  |
          +-------+-------+
          |               |
          v               v
     OPEN LIBRARY       GUTENDEX
          API              API
          |               |
          v               v
      JSON DATA        JSON DATA
          |               |
          +-------+-------+
                  |
                  v
          DATA NORMALIZATION
                  |
                  v
          INFORMATION COMPARISON
                  |
                  v
          INSIGHT GENERATION
                  |
                  v
          FINAL REPORT
                  |
                  v
        CHATGPT / GEMINI REVIEW
```

## 3. API INTEGRATION

### API 1: Open Library

Open Library provides book catalog information through its search API.

**Endpoint:**

`https://openlibrary.org/search.json`

**Example request:**

`https://openlibrary.org/search.json?q=python+programming&limit=5`

**Information retrieved:**

- Book title.
- Author name.
- First publication year.
- Number of editions.

### API 2: Gutendex

Gutendex provides information about books available through Project Gutenberg.

**Endpoint:**

`https://gutendex.com/books/`

**Example request:**

`https://gutendex.com/books/?search=python`

**Information retrieved:**

- Book title.
- Author information.
- Download count.
- Book subjects.

### API Comparison

| Feature | Open Library | Gutendex |
|---|---|---|
| Main purpose | Book catalog search | Project Gutenberg book search |
| API response | JSON | JSON |
| Book title | Available | Available |
| Author | Available when recorded | Available when recorded |
| Publication year | Available when recorded | Not provided as a general publication-year field |
| Download count | Not included in the selected search fields | Available |
| API key | Not required | Not required |

## 4. PYTHON CODE GENERATION

**Prompt given to ChatGPT:**

Develop a Python program that connects to Open Library and Gutendex APIs. Accept a search keyword, retrieve book records from both sources, process the JSON responses and display the titles, authors and relevant information. Include error handling and a comparison summary.

### AI-Assisted Python Implementation

Save the following program as `main.py`.

```python
import json
import urllib.parse
import urllib.request
import urllib.error


OPEN_LIBRARY_URL = "https://openlibrary.org/search.json"
GUTENDEX_URL = "https://gutendex.com/books/"


def request_json(url):
    """Retrieve JSON data from a public API."""

    request = urllib.request.Request(
        url,
        headers={"User-Agent": "BookComparisonApp/1.0"}
    )

    with urllib.request.urlopen(request, timeout=10) as response:
        return json.loads(response.read().decode("utf-8"))


def search_open_library(keyword):

    params = urllib.parse.urlencode({
        "q": keyword,
        "limit": 10,
        "fields": "title,author_name,first_publish_year,edition_count"
    })

    data = request_json(f"{OPEN_LIBRARY_URL}?{params}")

    books = []

    for item in data.get("docs", []):

        books.append({
            "title": item.get("title", "Unknown"),
            "author": ", ".join(
                item.get("author_name", [])
            ) or "Unknown",
            "year": item.get("first_publish_year"),
            "editions": item.get("edition_count")
        })

    return books


def search_gutendex(keyword):

    params = urllib.parse.urlencode({
        "search": keyword
    })

    data = request_json(f"{GUTENDEX_URL}?{params}")

    books = []

    for item in data.get("results", []):

        authors = [
            author.get("name", "Unknown")
            for author in item.get("authors", [])
        ]

        books.append({
            "title": item.get("title", "Unknown"),
            "author": ", ".join(authors) or "Unknown",
            "downloads": item.get("download_count", 0),
            "subjects": item.get("subjects", [])
        })

    return books


def normalize_title(title):

    return " ".join(
        title.casefold().split()
    )


def compare_books(open_books, gutenberg_books):

    open_titles = {
        normalize_title(book["title"])
        for book in open_books
    }

    gutenberg_titles = {
        normalize_title(book["title"])
        for book in gutenberg_books
    }

    common = open_titles & gutenberg_titles

    only_open = open_titles - gutenberg_titles

    only_gutenberg = gutenberg_titles - open_titles

    return {
        "common": common,
        "open_only": only_open,
        "gutenberg_only": only_gutenberg
    }


def generate_insights(open_books, gutenberg_books, comparison):

    insights = []

    insights.append(
        f"Open Library returned {len(open_books)} records."
    )

    insights.append(
        f"Gutendex returned {len(gutenberg_books)} records."
    )

    insights.append(
        f"Matching normalized titles: {len(comparison['common'])}."
    )

    insights.append(
        f"Open Library-only titles: {len(comparison['open_only'])}."
    )

    insights.append(
        f"Gutendex-only titles: {len(comparison['gutenberg_only'])}."
    )

    if not open_books and not gutenberg_books:
        insights.append(
            "No results were returned by either source."
        )

    elif not comparison["common"]:
        insights.append(
            "No exact normalized title matches were found. "
            "The sources may contain different editions, "
            "spellings or catalog records."
        )

    else:
        insights.append(
            "Both sources contain records with matching normalized titles."
        )

    return insights


def display_results(keyword, open_books, gutenberg_books, comparison):

    print("\n" + "=" * 55)
    print("MULTI-API BOOK INFORMATION COMPARISON")
    print("=" * 55)

    print("\nSearch Keyword:", keyword)

    print("\nOPEN LIBRARY RESULTS")

    for index, book in enumerate(open_books, start=1):

        print(f"\n{index}. {book['title']}")
        print("   Author:", book["author"])
        print("   First Publication Year:", book["year"])
        print("   Editions:", book["editions"])

    print("\nGUTENDEX RESULTS")

    for index, book in enumerate(gutenberg_books, start=1):

        print(f"\n{index}. {book['title']}")
        print("   Author:", book["author"])
        print("   Downloads:", book["downloads"])

    print("\nCOMPARISON SUMMARY")

    print("Matching titles:", len(comparison["common"]))
    print("Open Library only:", len(comparison["open_only"]))
    print("Gutendex only:", len(comparison["gutenberg_only"]))

    print("\nACTIONABLE INSIGHTS")

    for insight in generate_insights(
        open_books,
        gutenberg_books,
        comparison
    ):
        print("-", insight)


def main():

    keyword = input(
        "Enter a book title or search keyword: "
    ).strip()

    if not keyword:
        print("Error: Search keyword cannot be empty.")
        return

    try:

        open_books = search_open_library(keyword)

        gutenberg_books = search_gutendex(keyword)

        comparison = compare_books(
            open_books,
            gutenberg_books
        )

        display_results(
            keyword,
            open_books,
            gutenberg_books,
            comparison
        )

    except urllib.error.HTTPError as error:

        print("API Error:", error.code, error.reason)

    except urllib.error.URLError as error:

        print("Network Error:", error.reason)

    except TimeoutError:

        print("Request timed out. Please try again.")

    except json.JSONDecodeError:

        print("Invalid JSON response received from an API.")

    except Exception as error:

        print("Unexpected Error:", error)


if __name__ == "__main__":
    main()
```

## 5. SAMPLE INPUT AND OUTPUT

**Sample Input:**

```text
Enter a book title or search keyword: Python
```

**Expected Output Structure:**

```text
=======================================================
MULTI-API BOOK INFORMATION COMPARISON
=======================================================

Search Keyword: Python

OPEN LIBRARY RESULTS

1. Example Book Title
   Author: Example Author
   First Publication Year: 2020
   Editions: 5

GUTENDEX RESULTS

1. Example Book Title
   Author: Example Author
   Downloads: 1250

COMPARISON SUMMARY

Matching titles: 1
Open Library only: 4
Gutendex only: 2

ACTIONABLE INSIGHTS

- Open Library returned 5 records.
- Gutendex returned 3 records.
- Matching normalized titles: 1.
- Open Library-only titles: 4.
- Gutendex-only titles: 2.
```

**Note:** The displayed book names and numerical values above are illustrative, not verified live API results. Actual output depends on the APIs' current responses and search keyword.

## 6. BUG IDENTIFICATION AND DEBUGGING

The program was reviewed for common API integration and data-processing errors.

| Potential Bug | Reason | Debugging Strategy |
|---|---|---|
| Empty search keyword | User submits blank input | Validate before sending requests |
| Network failure | Internet connection is unavailable | Catch URL errors |
| API timeout | Server takes too long to respond | Set a request timeout |
| Invalid JSON | API returns unexpected content | Catch JSON decoding errors |
| Missing author | Some catalog records have no author | Use a default value |
| Different title formatting | Case and spacing differences | Normalize titles before comparison |
| Missing publication year | Some records have incomplete metadata | Handle missing values |
| API rate limits | Too many requests in a short period | Handle HTTP errors and retry later |

### Debugging Prompt for Gemini

"Act as a Python debugging specialist. Review this multi-API book comparison program. Identify possible runtime errors, incorrect assumptions about JSON fields, network failure conditions and inefficient processing. Suggest corrections while preserving the original functionality."

## 7. OPTIMIZATION STRATEGIES

The application uses several implementation strategies to improve maintainability and reliability.

| Strategy | Implementation |
|---|---|
| Modular programming | Separate functions for each API |
| Data normalization | Convert titles to lowercase and standardize spaces |
| Efficient comparison | Use Python sets for matching titles |
| Error handling | Handle network, HTTP and JSON errors |
| Input validation | Reject empty search terms |
| Request timeout | Prevent indefinitely waiting for API responses |
| Structured data | Store API records in dictionaries |

### Why Set-Based Comparison?

Instead of comparing every book record against every other record, the application creates sets of normalized titles.

Set intersection identifies common titles, while set difference identifies source-specific titles.

For the returned title sets, this approach has approximately O(n + m) average time complexity, where n and m represent the number of records from the two APIs.

## 8. AUTOMATED UNIT TESTING

Unit testing verifies that the comparison and normalization functions behave correctly.

Save the following program as `test_main.py`.

```python
import unittest

from main import normalize_title, compare_books, generate_insights


class BookComparisonTests(unittest.TestCase):

    def setUp(self):

        self.open_books = [
            {"title": "Python Programming"},
            {"title": "Learning Java"},
            {"title": "Data Science"}
        ]

        self.gutenberg_books = [
            {"title": "python programming"},
            {"title": "Computer Science"}
        ]

    def test_title_normalization(self):

        result = normalize_title("  PYTHON   Programming  ")

        self.assertEqual(
            result,
            "python programming"
        )

    def test_matching_titles(self):

        result = compare_books(
            self.open_books,
            self.gutenberg_books
        )

        self.assertIn(
            "python programming",
            result["common"]
        )

    def test_open_library_only(self):

        result = compare_books(
            self.open_books,
            self.gutenberg_books
        )

        self.assertIn(
            "learning java",
            result["open_only"]
        )

    def test_gutenberg_only(self):

        result = compare_books(
            self.open_books,
            self.gutenberg_books
        )

        self.assertIn(
            "computer science",
            result["gutenberg_only"]
        )

    def test_empty_data(self):

        result = compare_books([], [])

        self.assertEqual(len(result["common"]), 0)

    def test_insight_generation(self):

        comparison = compare_books(
            self.open_books,
            self.gutenberg_books
        )

        insights = generate_insights(
            self.open_books,
            self.gutenberg_books,
            comparison
        )

        self.assertGreater(len(insights), 0)


if __name__ == "__main__":
    unittest.main()
```

**Execution Command:**

```bash
python -m unittest -v
```

**Expected Test Result:**

```text
test_empty_data ... ok
test_gutenberg_only ... ok
test_insight_generation ... ok
test_matching_titles ... ok
test_open_library_only ... ok
test_title_normalization ... ok

Ran 6 tests

OK
```

The expected result assumes the supplied implementation and test file are saved correctly.

## 9. TIME AND SPACE COMPLEXITY ANALYSIS

Let:

- n = number of records returned by Open Library.
- m = number of records returned by Gutendex.
- L = average length of a book title.

| Operation | Time Complexity |
|---|---|
| API request | Depends on network and server response time |
| JSON processing | O(n + m), excluding string lengths |
| Title normalization | O((n + m) × L) |
| Set creation | O(n + m) average |
| Set intersection | O(min(n, m)) average |
| Set difference | O(n + m) average |

**Space Complexity:** O((n + m) × L) for storing and normalizing the returned titles and records, excluding the raw HTTP response buffers.

The application is suitable for small and moderate search-result collections.

## 10. MULTIPLE AI TOOLS COMPARISON

ChatGPT and Google Gemini can be used independently to review the same Python implementation.

### Prompt Given to ChatGPT

"Review the Python multi-API book comparison application. Evaluate its API integration, modular structure, error handling, performance and testing. Suggest improvements and identify possible bugs."

### Prompt Given to Google Gemini

"Analyse this Python API aggregation application from a software engineering perspective. Examine its JSON processing, title matching algorithm, network reliability and code maintainability. Recommend alternative implementation strategies."

### Comparison Table

| Evaluation Criteria | ChatGPT | Google Gemini |
|---|---|---|
| Code generation | Can generate modular Python implementations | Can generate alternative Python implementations |
| API integration review | Can inspect request and response handling | Can inspect API usage and data processing |
| Debugging | Can identify potential logical and runtime errors | Can suggest corrections and alternative approaches |
| Optimization | Can recommend efficient data structures | Can suggest performance improvements |
| Unit testing | Can generate test scenarios | Can generate additional test cases |
| Documentation | Can explain program architecture | Can prepare technical explanations |

**Observation:**

Both AI tools can assist with programming, debugging and optimization. Their suggestions should be checked by executing the code and verifying the actual API responses.

## 11. MANUAL CODING VS AI-ASSISTED CODING

| Criteria | Manual Programming | AI-Assisted Programming |
|---|---|---|
| Code development | Written independently | AI provides initial implementation suggestions |
| API integration | Developer studies API documentation | AI can explain endpoints and request formats |
| Debugging | Errors identified manually | AI suggests possible causes and corrections |
| Optimization | Developer selects algorithms | AI suggests alternative data structures |
| Testing | Test cases written manually | AI can generate test cases |
| Documentation | Written by developer | AI can assist in documentation |
| Verification | Developer executes and reviews code | Developer must still validate AI-generated code |

## 12. CODE QUALITY ANALYSIS

The developed application is evaluated using the following criteria.

**Readability:**  
The program uses meaningful function names and separates API communication, data comparison and output generation.

**Correctness:**  
The application retrieves information from two APIs and compares normalized book titles.

**Reliability:**  
Network errors, invalid JSON and missing metadata are handled using exception handling and default values.

**Efficiency:**  
Set operations reduce the overhead of comparing book titles.

**Maintainability:**  
Independent functions make it easier to modify or replace an API without rewriting the entire application.

**Testability:**  
The comparison and normalization functions can be tested independently using Python's unittest framework.

## 13. ACTIONABLE INSIGHTS

The application generates observations based on the collected API responses.

Examples include:

1. Identify book titles appearing in both catalogs.
2. Identify titles returned by only one source.
3. Compare publication information when available.
4. Examine download counts for Gutenberg records.
5. Identify missing metadata that may require further investigation.
6. Use multiple sources to obtain a broader view of available catalog information.

The application does not treat download counts as a measure of book quality or popularity across all platforms.

## 14. AI-BASED INSIGHT ANALYSIS

The collected comparison output can be submitted to ChatGPT and Gemini for further interpretation.

**Prompt:**

"Act as a data analysis assistant. Examine the following book catalog comparison results. Identify common records, source-specific records, missing information and possible data-quality issues. Provide five useful observations and suggest practical improvements to the comparison system. Do not assume that missing records indicate that a book is unavailable."

This approach combines programmatic comparison with AI-assisted interpretation.

## 15. RESULT

The Multi-API Book Discovery and Information Comparison System was developed using Python.

The application connects to Open Library and Gutendex, retrieves book information, processes JSON responses, compares normalized titles and generates a structured report.

Automated unit tests were also designed to verify the correctness of the data comparison functions.

## CONCLUSION

This experiment demonstrates the practical application of AI-assisted programming and multiple API integration techniques.

The developed system uses independent public APIs to retrieve and compare book information. Python functions, JSON processing, set-based comparison and exception handling provide a structured implementation.

ChatGPT and Google Gemini can assist with code generation, debugging, optimization and test-case development. However, generated suggestions must be validated through actual execution and testing.

Thus, the experiment demonstrates how multiple AI tools and API-based programming can be combined to develop a useful information comparison application.

## REFERENCES

1. Open Library Search API – https://openlibrary.org/developers/api
2. Gutendex API – https://gutendex.com/
3. Python Documentation – https://docs.python.org/3/
4. Python urllib Documentation – https://docs.python.org/3/library/urllib.html
5. Python unittest Documentation – https://docs.python.org/3/library/unittest.html
