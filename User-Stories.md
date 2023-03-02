## [#12](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/12)
As an admin, I want to be able to see and delete any job offer so that I can manage all job offers.<br/>
<b>3 points</b>: Have to request and display all job offers from the database, and have to implement the deletion of any offer. Frontend is already done from #5, so little effort for the UI.<br/>
<b>Risk</b>: Similar to #5, too many job postings can create lag for weaker computers. Low probability. The webpage could freeze which would be very unpleasant for the admin.<br/><br/>

## [#11](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/11)
As an admin, I want to be able to see and delete any user so that I can manage all users.<br/>
<b>5 points</b>: Have to request and display all users from the database and have to implement the deletion of any user. The page design and format are different from the rest, so it will take more effort.<br/>
<b>Risk</b>: Too many users can create lag for weaker computers. Medium probability. The webpage could freeze which would be very unpleasant for the admin.<br/><br/>

## [#10](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/10)
As an employer, I want to be able to receive notifications about new candidates so that I can view them.<br/>
<b>6 points</b>: Have to implement attributes in the database to know who are the new candidates and to be able to discard notifications. Have to build scalable UI so the page looks fine with a lot of notifications.<br/>
<b>Risk</b>: This isn't good on a large scale with hundreds of applicants; loading so many notifications will lag the website for users with weak computers. Very low probability at our scale. The webpage could freeze or could get flooded with a huge amount of notifications which would be very unpleasant for the user.<br/><br/>

## [#9](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/9)
As an employer, I want to be able to accept/reject candidates so that I can schedule interviews.<br/>
<b>10 points</b>: A lot of features to implement: listing all candidates, selecting which ones to refuse, which ones to interview, checking candidates' CVs, UI to select date and time, etc.<br/>
<b>Risk</b>: No risks involved.<br/><br/>

## [#8](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/8)
As an employer, I want to be able to create new job offers so that students can apply.<br/>
<b>3 points</b>: Backend is set up. The frontend page will contain a form and will transmit the information to the backend.<br/>
<b>Risk</b>: The employer could write malicious code in the description because we're using the @html tag, which is read as html code instead of plain text. In other words, there isn't any sanitization of what's inside {@html ...}, so there's a risk of XSS attacks. Very low probability. A skilled hacker could exploit this and, for example, gather personal information for users.<br/><br/>

## [#7](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/7)
As an employer, I want to be able to edit my job offers so that I can keep them up to date.<br/>
<b>3 points</b>: Backend is set up. The frontend page will get the job information from the database and will transmit the new edits to the backend.<br/>
<b>Risk</b>: Employers can edit their postings anytime, so students could apply to jobs where the description changed during the application. Students might apply to jobs that end up being completely different than what they expected.<br/><br/>

## [#6](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/6)
As a student, I want to be able to receive notifications so that I know about upcoming interviews.<br/>
<b>3 points</b>: Have to set up lists of interviews in the users' database. The frontend page will request them and will display them correctly. We also have to delete past interviews.<br/>
<b>Risk</b>: Employers could send fraudulent links instead of real Zoom or Teams links. Very low probability. Students could get scammed when clicking on their interview links.<br/><br/>

## [#5](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/5)
As a student, I want to be able to view all job offers so that I can apply to them.<br/>
<b>4 points</b>: Mainly reading information from the database, but will also implement a search function, which adds to the complexity.<br/>
<b>Risk</b>: Too many job postings can create lag for weaker computers. Low probability. The webpage could freeze which would be very unpleasant for the user.<br/><br/>

## [#4](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/4)
As a student, I want to be able to upload files so that I can upload my CV to my profile.<br/>
<b>4 points</b>: Simple task, but we have no experience in uploading files to MongoDB.<br/>
<b>Risk</b>: Students could upload viruses. Very low probability. Employers could download viruses when viewing their applicants.<br/><br/>

## [#15](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/15)
As a user, I want to be able to sign up with a username and password so that I can create a new account.<br/>
<b>3 points</b>: Have to be able to sign up as a student or as an employer. Extra feature if we have time: minimum requirements for passwords.<br/>
<b>Risk</b>: Anyone can create an account, no real-life authentication, high probability. Our site could be flooded with fake job postings and applications.<br/><br/>

## [#3](https://github.com/Mika24boss/AsianQuadPower-soen341project2023/issues/3)
As a user, I want to be able to sign in with a username and password so that I can access my profile.<br/>
<b>3 points</b>: Have to encrypt the information, then check if it matches with a user in the backend. Have to remember if the user is logged in throughout the pages.<br/>
<b>Risk</b>: Brute force attack, very low probability. Intruders could gain access to restricted web pages.<br/><br/><br/>

##
### Countermeasures:
- When signing up, minimum password requirements, and verify that student emails are associated with an educational institution, and that employer emails are authorized.
- Check uploaded files and posted links with an anti-virus.
- Load only a few job postings on the webpage at a time.

##
### Extra features:
- Search for job offers
- Employers can deactivate job offers
- Minimum requirements for passwords