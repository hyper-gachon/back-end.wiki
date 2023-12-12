Welcome to the back-end wiki!
This is the backend of the hypergachon project.

# Framework
### Amazon EC2
- Ubuntu
### Amazon RDS
- user, advertisement information
### Spring
- org.springframework.boot version '3.1.1'
- io.spring.dependency-management version '1.1.0'

# apis
- user-controller (/users)
  - POST sign-in
  - POST login
  - POST check-emails
  - POST access
  - GET send-emails
- advertise-controller (/advertises)
  - GET 
  - POST 
  - PATCH
  - GET /{postId}
  - DELETE /{postId}
  - GET test
  - GET all
- location-controller (/locations)
  - GET building
  - GET around
- full-notice-controller (/crawling)
  - GET fullnotice
- academic-schedule-controller (/crawling)
  - GET academic_schedule
- cybercampus (/crawling)
  - GET cybercampus

# crawling sources
- full notice: https://www.gachon.ac.kr/kor/7986/subview.do
- academic_schedule: https://www.gachon.ac.kr/kor/1075/subview.do
- cyber campus: https://cyber.gachon.ac.kr/
