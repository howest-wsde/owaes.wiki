#Welcome to the OWAES wiki!
##What is OWAES?
OWAES is a social platform originally created with ESF (European Social Fund) funding by Howest, University College of West-Flanders, meant to help job seekers who have difficulties in finding a new job and students who want to gain first time work experience or on the job training. It helps people build informal networks of on the job training and education.

The platform uses gamification to stimulate users to become and stay active on the platform. The main goal of OWAES is to improve your professional visibility by enhancing your network and augmenting the quality of your personal profile.

##The market principle
The platform also makes use of a complementary currency system only usable on the platform that cannot be converted into regular currencies (Euros, Dollars, ...). You earn credits by completing work offers and by sharing infrastructure or equipment. You can spend your credits on courses and by using infrastructure or equipment.

#About the project and the platform
* [What](What)
* [Who](Who)
* [Goal](Goal)
* [Partners](Partners)

#Working on OWAES
* [Getting started](Basis)
* [Setting up a development environment](Setting-up-a-development-environment)
* [Using Git](using-git)
* [Reporting a bug](https://github.com/owaes/owaes/issues)
* [Contributing](Contributing)
* [Documentation](Documentation)


##Getting started<br>

###1. Repository structure<br>
The repository has 4 branches “0-work”, “1-dev”, “2-beta” & “master”.<br>
0-work is where developers will work on. Which means, every collaborator must work on this branch.<br>
1-dev is used when 0-work has working code by merging 0-work into 1-dev.<br>
2-beta is used the same way as 1-dev if the code on 1-dev has passed the tests.<br>
And last the master branch will contain code from 2-beta after satisfying tests.<br>

###2. Deployments<br>
Each branch represents a state and are deployed on different domains with different databases.<br>
0-work: [https://work.owaes.org](https://work.owaes.org) (introduction new features and very little test data)<br>
1-dev: [https://dev.owaes.org](https://dev.owaes.org) (new features and dummy data, more or less a closed beta)<br>
2-beta: [https://demo.owaes.org](https://demo.owaes.org/login.php?demo) (open beta with data inserted by anyone)<br>
master: [https://start.owaes.org](https://start.owaes.org) (end version with stable features and real data from members)<br>



##Contributing
You can contribute by forking OWAES and sending pull requests afterwards.
* [Keeping your fork up-to-date](Keeping-your-fork-up-to-date)
* [Guidelines for accepting pull requests](Guidelines-for-accepting-pull-requests)

##Documentation
* [Everything to know about the database](documentations/OWAES-Database.pdf)
* [Website file structure](documentations/OWAES-Structure.pdf)
* [Git scenario's with screenshots](documentations/git-doc.pdf)

More information at [info.owaes](http://info.owaes.org/).
