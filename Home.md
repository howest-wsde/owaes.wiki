#Welcome to the OWAES wiki!
##What is OWAES?
OWAES is a social platform to help job seekers who have difficulties in finding a new job and students who want to gain first time work experience and on the job training.
The platform uses gamification to make finding offers more attractive.
You can also promote yourself by uploading work experiences and projects on your profile page. OWAES is all about building a portfolio to eventually score better in the labour market.

****Important!****
* The platform uses a complementary currency system only usable on the platform that cannot be converted into regular currencies (Euros, Dollars, ...)
* You earn credits by completing work offers and by sharing infrastructure or equipment.
* You can spend your credits on courses and by utilizing rooms or equipment.

* [Who](Who)
* [Goal](Goal)
* [Partners](Partners)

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

* [Setting up a development environment](Setting-up-a-development-environment)
* [Using Git](using-git)
* [Reporting a bug](https://github.com/owaes/owaes/issues)

##Contributing
You can contribute by forking OWAES and sending pull requests afterwards.
* [Keeping your fork up-to-date](Keeping-your-fork-up-to-date)
* [Guidelines for accepting pull requests](Guidelines-for-accepting-pull-requests)

##Documentation
* [Everything to know about the database](documentations/OWAES-Database.pdf)
* [Website file structure](documentations/OWAES-Structure.pdf)
* [Git scenario's with screenshots](documentations/git-doc.pdf)

More information at [info.owaes](http://info.owaes.org/).
