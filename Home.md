Welcome to the medigi wiki!

# Goals

Provide a digital platform to help users book medical appointments and other related services (tests, sample collection) for primary healthcare

## Roles/Actors
| Role | Description |
| --- | --- |
|Doctor | Person qualified/accredited as Medical practitioner, |
|User | Person seeking medical consultation, a patient |
|Medical Assistant/Clinic Manager | Person who manages his/her clinic(s)/hospital(s)|
|Business admin | Person who manages all clinics/hospitals |

>[!IMPORTANT]
>Each role has respective login urls. examples below

>medigi.com/user/login , medigi.com/doctor/login, medigi.com/manager/login

## Page/View and Functionalities

**1. User**
- User visits top domain main website, see various services (e.g., appointments for medical visit, lab sample collection, tele consultation)
- User can search/browse desired clinic, doctor (without login)
- New use can register/sign-up (name, age, gender, phone, email, village/address, pinched)
- User can login (via phone number, or account number)
- User can see list of Clinics (tagged by pin-code or Village/Area name), after login
- User can book appointments at a Clinic ( can choose doctor, date-time) and receive confirmation, after login
- User can also book appointment by calling Clinic phone number
- User can see past appointments, after login

 
**2. Doctor**
- Doctor can see statistics dashboard ( # of appointments by date-time , # tele-calls vs. visits, etc) , after login
- Doctor can see list his/her registered clinics
- Doctor can set availability ( start-date/time ~ end-date/time) for specific Clinic, and 
- Doctor can search patients
- Doctor can write medical notes for patient ( _patient will have notes from previous visits_ )
- Doctor can browse past medical notes of patient
>[!NOTE]
> A doctor can be associated with multiple clinic(s)/hospital(s)

**3. Clinic Manager/ Medical Assistant (MA)**
- MA can login
- MA can see statistics dashboard (# of appointments per doctor, # tele-calls vs. visits) on landing page, after login
- MA can register new doctor ( name, age, gender, specialisation, registration/license number, college(s)/degree(s)
- MA can see doctor's availability, based on doctor's preference set by him/her -self. The page/UI will present list of doctors' availability
- MA can schedule appointments, based on user/patients telephone requests
- System would issue/generate a queue number/token for each patient, once appointment is submitted, and send via sms/email or phone call
- MA can issue health passbook to new users (if user/patient does not have one)
>[!NOTE]
> Clinic Manager can own multiple clinics


**4. Business Admin (BA)**
- BA can login
- BA can see statistics dashboard ( # of doctors per clinic, # of appointments per clinic) on landing page, after login
- BA can register new Clinic (name, owner's name, trade license no., address, office hours)
- BA can register 1-2 medical assistants for Clinic



## Design Guidelines
- light weight design
- responsive user interface
- lighter colour themes ( preferably white/off-white background and contrasting colour - eg., shades of #blueoka, or whichever fits)
>[!TIP]
>use domestic pictures/images/photos of persons (users, agents or doctors)

## web page design link
https://www.canva.com/design/DAF3CtGHGX4/lqjC7lHtIFg9H8JydSDi3w/edit?utm_content=DAF3CtGHGX4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton


https://rb.gy/l81tgu