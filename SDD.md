# Software Design Document (SDD)
**Project Title:** BIK20303 Group 1 Project
**Group Members:** Mugish, Pravineish, Anash

---

## Chapter 9: Software Design Documentation

### 9.1 Process Design Language (PDL) Pseudocode

### Module: User Login (PDL)

PROCEDURE AuthenticateUser(username, password)
INPUT: username (String), password (String)
OUTPUT: sessionToken OR ErrorMessage

IF username IS EMPTY OR password IS EMPTY THEN
RETURN "Error: All fields are required"
END IF

userRecord <- QueryDatabase(username)
IF userRecord EXISTS AND VerifyHash(password, userRecord.hash) THEN
sessionToken <- GenerateToken(userRecord.id)
RETURN sessionToken
ELSE
RETURN "Error: Invalid credentials"
END IF
END PROCEDURE


### 9.2 Design Document Structure
- Architecture Overview
- Data Design
- User Interface Design

### 9.3 Version Control Collaboration
- Git Workflow & Living Docs
- SQA Peer Walkthroughs & Audits