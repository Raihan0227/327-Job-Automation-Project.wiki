### Expanded Use Case 1:
**Actor:** User
**Description:** The user registers an account with the system by providing their name, email, password, and other personal details.
**Exception:** If the user enters invalid or incomplete information, the system will display an error message and ask the user to correct their input.
**Precondition:** The user does not have an existing account with the system.
**Postcondition:** The user has a valid account with the system and can access its features.

Expanded Use Case 2:

Actor: User
Description: The user logs in to the system by entering their email and password.
Exception: If the user enters incorrect credentials, the system will display an error message and ask the user to try again.
Precondition: The user has a registered account with the system.
Postcondition: The user is authenticated and can access their profile and preferences.

Expanded Use Case 3:

Actor: User
Description: The user searches for jobs by entering keywords, location, salary range, and other filters.
Exception: If the user enters invalid or empty search criteria, the system will display a warning message and ask the user to modify their input.
Precondition: The user is logged in to the system.
Postcondition: The system displays a list of relevant jobs that match the user's search criteria.

Expanded Use Case 4:

Actor: User
Description: The user enters their job preferences by selecting their preferred industry, role, skills, experience level, and other criteria.
Exception: If the user enters invalid or empty preferences, the system will display a warning message and ask the user to modify their input.
Precondition: The user is logged in to the system.
Postcondition: The system saves the user's job preferences and uses them to filter and rank the jobs that are scraped from online job sites.

Expanded Use Case 5:

Actor: User
Description: The user uploads their documents such as resume, cover letter, certificates, and references to the system.
Exception: If the user uploads invalid or corrupted files, the system will display an error message and ask the user to upload valid files.
Precondition: The user is logged in to the system and has searched for jobs.
Postcondition: The system stores the user's documents and makes them available for applying to jobs.

Expanded Use Case 6:

Actor: User
Description: The user applies for a job by selecting one of the jobs from the list and clicking on the apply button.
Exception: If the user has not uploaded their documents or if the job has expired or been filled, the system will display an error message and ask the user to upload their documents or choose another job.
Precondition: The user is logged in to the system, has searched for jobs, has entered their job preferences, and has uploaded their documents.
Postcondition: The system sends the user's application to the employer and notifies the user of the status of their application.

Expanded Use Case 7:

Actor: Admin
Description: The admin saves the job information by selecting the jobs that are scraped from online job sites and entering their details such as title, description, employer, location, salary, requirements, and deadline.
Exception: If the admin enters invalid or incomplete information, the system will display an error message and ask the admin to correct their input.
Precondition: The admin is logged in to the system and has access to the scraped jobs.
Postcondition: The system saves the job information and makes it available for the users to search and apply.

Expanded Use Case 8:

Actor: Admin
Description: The admin manages the user accounts by viewing, editing, deleting, or suspending the users who have registered with the system.
Exception: If the admin tries to perform an unauthorized or invalid action, the system will display an error message and ask the admin to choose a valid option.
Precondition: The admin is logged in to the system and has access to the user database.
Postcondition: The system updates the user accounts according to the admin's action and notifies the affected users.

Expanded Use Case 9:

Actor: Admin
Description: The admin verifies the documents that the users have uploaded to the system by checking their validity, authenticity, and relevance.
Exception: If the admin finds any document that is invalid, fake, or irrelevant, the system will display a warning message and ask the admin to reject or request a new document from the user.
Precondition: The admin is logged in to the system and has access to the document database.
Postcondition: The system updates the document status according to the admin's verification and notifies the users.

Expanded Use Case 10:

Actor: System
Description: The system scrapes data from online job sites by using web crawling techniques and extracting relevant information from the web pages.
Exception: If the system encounters any error or obstacle while scraping data, such as broken links, captcha, or anti-scraping measures, the system will display a log message and try to resolve or bypass the issue.
Precondition: The system has access to the internet and a list of online job sites to scrape from.
Postcondition: The system stores the scraped data in a temporary database and makes it available for the admin to save.

Expanded Use Case 11:

Actor: System
Description: The system sends notifications to the users by comparing their job preferences with the saved job information and finding matches that meet or exceed their criteria.
Exception: If the system fails to send notifications due to network issues or user settings, the system will display a log message and try to resend or save them for later delivery.
Precondition: The system has access to the user preferences and the saved job information databases Postcondition: The system delivers notifications to the users via email or SMS and updates their notification status.
