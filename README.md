<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Secure Packages with CodeArtifact

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codeartifact-updated)

**Author:** Tyler Golpe  
**Email:** tylerogolpe@gmail.com

---

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Introducing Today's Project!

In this project, I will demonstrate the configuration of AWS CodeArtifact. I'm doing this project to continue refining my DevOps/AWS knowledge.

### Key tools and concepts

The service I used primarily was CodeArtifact. Key concepts I reinforced were private package dependency connections & initializations, IAM roles and permission sets, and of course, extra security principles. 

### Project reflection

This project took me approximately and hour and a half. I wouldn't say there was necessarily a challenging part to this day's project, as it was mostly a lot of other small parts. It was most rewarding to get the IAM permission set just right to allow exactly the permissions my EC2 instance needed to perform all of the CodeArtifact actions that I required.

This project is part three of a series of DevOps projects where I'm building a CI/CD pipeline! I'll be working on the next project hopefully this week! I wanted to take some time to host a language-translation project from Fortran to Java, so that will probably come first.

---

## CodeArtifact Repository

CodeArtifact is a centralized package repository, with a focus on security, reliability, and control. 

A domain is basically a CodeArtifact folder. My domain is titled "nextwork" in this case.

A CodeArtifact repository can have an upstream repository, which means if the packages we require are not found in our CodeArtifact repository, AWS will search the upstream repository as a backup option. My repository's upstream repository is Maven Central in this case.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-codeartifact-updated_n4o5p6q7)

---

## CodeArtifact Security

### Issue

To access CodeArtifact, we need an authorization token. This is to ensure only the proper access is granted to the proper users/applications.

### Resolution

To ensure I would get no permissions errors, I made sure to create the IAM policy and attach the IAM role before attempting to create a CodeArtifact authorization token.

It's security best practice to use IAM roles because we can ensure that users only have the minimum amount of access to their required resources. If a user's position changes in the company, we can simply assign a different role (with different access assigned) instead of having to rewrite or reattach entire permission sets.

---

## The JSON policy attached to my role

The JSON policy I set up grants "allow" access with CodeArtifact to getting authorization tokens, getting repository endpoints, and reading form the repository.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-codeartifact-updated_23rp7q8r9)

---

## Maven and CodeArtifact

### To test the connection between Maven and CodeArtifact, I compiled my web app using settings.xml

The settings.xml file configures Maven to add any project dependencies into the correct areas. There are "instructions" on how to authenticate to our server, what profile to use for the repositories, and we've included a mirror as well that captures all connections and routes them to our repository instead of a public one.

We initially compile our Maven application, passing in the settings file through a flag. In this case, the compilation is a test-build of our webapp to ensure that it will run.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-codeartifact-updated_c17eace8)

---

## Verify Connection

After compiling, I checked the repository I configured earlier. I saw that all of the packages required were properly gathered and stored.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Uploading My Own Packages

In a project extension, I also decided to push my own custom package to the CodeArtifact repository. This is useful in situations where proprietary packages or proprietary package modifications are necessary, and must stay isolated.

To create my own package, I created a simple text file, and then compressed it into a .tar.gz file. I also generated a security hash because every package published to CodeArtifact requires a security hash to verify its integrity, and because it's best practice to always have a way for developers to ensure that any file used was not tampered with before reaching the destination application.

To publish the package, I ran the CodeArtifact command "publish-package-version" after adding the correct permission to the original IAM role assigned to my EC2 instance. When I look at the package details in CodeArtifact, I can see the version, publish date, origin, and the origin type (external, internal).

To validate my packages, I then used the CodeArtifact "get-package-version-asset" command (after once again modifying the IAM role's permission set) before extracting and reading the file. I saw my original package's contents, so I know it worked.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-codeartifact-updated_sm12-upload)

---

---
