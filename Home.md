#  mifosx

## Developer instructions

### Fork the project on your personal github account.

### Clone the repository to your local machine. 

Create a directory in which you want the cloned project to exist within: e.g. in directory c:/dev/githubrepos/

`git clone [fork repository url]`

You should have a directory structure like the following:

mifosx:
  - mifosng-data
  - mifosng-individual-lending-app
  - mifosng-provider

### Latest version of Gradle is installed

Download gradle from www.gradle.org, be sure to following instructions for installation at http://gradle.org/docs/current/userguide/installation.html

Test gradle installation:

`gradle -version`

This should output some information about version of gradle you are using.

### Eclipsify your application

Move into the mifosng-data directory.

Execute the following:
`gradle clean cleanEclipse eclipse`
when this finishes do 
`gradle clean build uploadArchives`

Move into the mifosng-provider directory.

Execute the following:
`gradle clean cleanEclipse eclipse`
when this finishes do 
`gradle clean war`

Move into the mifosng-individual-lending-app directory.

Execute the following:
`gradle clean cleanEclipse eclipse`
when this finishes do 
`gradle clean war`

Note: `gradle tasks` shows all tasks that can be executed in each directory.