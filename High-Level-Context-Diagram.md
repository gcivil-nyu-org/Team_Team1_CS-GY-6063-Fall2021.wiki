# High-Level Context Diagram
![](https://github.com/gcivil-nyu-org/Team_Team1_CS-GY-6063-Fall2021/blob/e585173f9a23d6ccffd68d4e615473d7ce5196f5/image/high_level_context_diagram.jpg).

# User Personas

## Provider
In our website, providers are people who provides mental health services with certain qualifications. They should be able to create/ cancel/ update available time slots for patients to make appointments. They can also answer patients' questions or comment patients' post in Forums. 

## Patient
Patient are our mainly served people in this web application. They should be able to search providers，make appointments and take a self-assessment. In Forums, they can post their questions or comment other patients' post. 

## Administrator
Administrator is to give both providers and users the better experience while they use this web application. Administrators should be able to manage provider and patient's account, verify provider's qualifications, and block the user whoever post inappropriate information on the website. 

# Epics

## Account Registration & Management - Patient & Provider
Patients and providers can register on our website by providing a username and password. They can reset their accounts if they forget the password. They can log in to our website with the accounts they created. They can also edit their profile to specify their needs and specialty.
* As a patient, I want to be able to create an account by providing an email, username and password.
* As a patient, I want to be able to log into my account using my username and password.
* As a patient, I want to be able to reset my account via email if I forget my password or username.
* As a patient, I want to be able to create, edit, and update my account profile.

The providers are also able to register by providing a username and password.
* As a provider, I want to sign up for a provider account by providing a business email, name and password.
* As a provider, I want to log into my account using username and password.
* As a provider, I want to reset my account via email if I forget the password.
* As a provider, I want to have a profile page, including edit description, show qualifications and contact information.

## Provide & Update available time slots - Provider
A provider account is able to manage its availability, such as providing time for patients to book, making changes to the available time, and also browsing already booked time slots.
* As a provider, I want to put in my available time slots for patients to book.
* As a provider, I want to be able to change/cancel my available time slots from time to time.
* As a provider, I want to browse my current booked appointment.

## Search and Browse Providers' available time - Patient
Patients can search Provider’s available time and specialties by using filters. They are able to browse provider’s profile information and select a time slot, then make an appointment. Provider’s profile displays basic information including provider name, location, available hours, specialties, and so on. 
* As a patient, I want to be able to browse providers’ profiles and specialities.
* As a patient, I want to be able to check providers' availability.
* As a patient, I want to be able to make or update an appointment with a provider.

## Post Comment Like in Forum - Patient & Provider
Patients can ask questions, give comments/likes on the other patient’s questions.
* As a patient, I want to ask questions regarding mental health.
* As a patient, I want to browse the other questions, give comments/likes to the answers in the forum.
Providers can answer questions.
* As a provider, I want to answer questions regarding mental health professionally.

## User Authentication - Administrator
As part of their profile, providers have the option to verify their qualification by providing supporting documentation, which is then reviewed by the administrator.
* As an administrator, I want to verify the provider's qualification by reviewing the documents they provide.

## User Management - Administrator
Administrators should be able to help users find if their account exists by checking their email address and reset their password. For some users who had unacceptable actions on this website, their account should be frozen. 
* As an administrator, I should be able to check if a user's account exists. 
* As an administrator, I should be able to help users to reset passwords. 

## Moderate posts - Administrator
Administrators should be able to manage posts and comments in Forums in order to build a better community. 
* As an administrator, I should be able to pin posts or comments in Forums.
* As an administrator, if someone is posting or commenting spam/ unhelpful messages, I can delete the message or post.
* As an administrator, I should be able to decide whether users have the ability to post/ comment on Forums.
