
## Functional Requirements:

- [x] Users should be able to query opinions for specific topics, such as products, services, elections, celebrities, and sports clubs.
- [x] The system should have a homepage where users can enter a keyword, start date, and finish date for analysis.
- [x] The system should include a "Mine" button that initiates the fetching and analysis process when clicked.
- [x] The system should be able to fetch information from one or more social media platforms such as Twitter, Reddit, and Instagram.
- [x] The system should have an opinions page that displays the analysis results.
- [x] The system should perform sentiment analysis on the opinions retrieved from Reddit, categorizing them as positive, negative, or neutral.
- [x] The system should preprocess the data before starting analyze.
- [x] The system should have an algorithm to score the sentiments of a post.
- [x] The preprocessing should include spelling correction, noun phrase extraction, stop word extraction.
- [x] The system should only include the sentiments of texts that have less than 0.3 subjectivity.
- [x] The opinions page should include a sentiment table that summarizes the sentiments (positive, neutral, negative) found in the collected opinions.
- [x] The opinions page should present a graphical representation of the daily trends of opinions over the specified timeframe in the form of a trends graph.
- [x] The trends graph should include linear regression lines to aid in visualizing the sentiment trends.
- [x] The opinions page should include a word cloud that visually represents the most commonly used words in the collected opinions.
- [x] The opinions page should display individual opinion posts as cards, including the title, a truncated portion of the text (if available), and the sentiment of the opinion.
- [x] Users shall be able to scroll through the cards to read different opinions shared by users.
- [x] Users shall be able to click and navigate the analyzed posts.
- [x] Users shall be able to see ratings of the singular posts.
- [x] Users shall be able to make another query to compare another keyword with the analyzed one, within the same time interval.
- [x] The system should be able to analyze the trends changing opinions over time, such as those related to sports and elections.
- [x] The system should be able to collect up-to-date information from the internet.
- [x] The system should not allow any user to query a keyword more than 10 times in a minute.
- [x] The system should recognize emojis in posts.
- [x] The system should include emojis when creating a score for sentiment.


## Non-Functional Requirements:

### Technology:

- [x] The system should be developed using Django, a Python web framework.

### Performance:

- [x] The system should be able to handle a large number of concurrent user requests without significant performance degradation.
- [x] The system should have efficient algorithms and data structures to process and analyze opinions in a timely manner.

### Reliability:

- [x] The system should have mechanisms to handle and recover from system failures or errors gracefully.
- [x] The system should be designed to be running 7/24.

### Usability:

- [x] The system should have a user-friendly and intuitive interface that is easy to navigate and understand.
- [x] The system should provide clear instructions and guidance to users on how to use the application effectively.
- [x] The system should have responsive design to ensure a consistent user experience across different devices and screen sizes.


### Maintainability:

- [x] Users shall be able to toggle of wordcloud and posts section to compare the graphs better.
- [x] The system should follow coding standards and best practices to ensure code readability and maintainability.
- [x] The system should be well-documented with clear and up-to-date documentation to aid in system maintenance and future enhancements.
- [x] The system should minimize code duplication and enforce a modular design to facilitate easier maintenance and code reuse.

### Testing and Debugging:

- [x] The system should be thoroughly tested with unit tests and debugged.
