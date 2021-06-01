\-- Main.OpeoluwaEweje - 14 Aug 2017

This page contains Github instructions to help new developers catch onto
getting the jUCMNav source code from Github. This Github instructions is
ordered in a step wise manner and should be followed sequentially.

### Connecting Eclipse with Github\<br /\>Steps to be taken:

1\) Sign Up for Github\<br /\>2) Installing EGit\<br /\>3) Create a DSA
Key in Eclipse\<br /\>4) Register DSA Key with Github\<br /\>5) Create
Repository on Github\<br /\>6) Import Github Repository into eclipse\<br
/\>7) Link Eclipse Project with Github Repository\<br /\>8) Uploading
Project Sources to Github[\<br /\>](GitHub)

#### 

#### Step 1: Sign Up for Github

That’s the easiest part, just go to \<a href='<https://github.com/>'
target='\_blank'\><https://github.com/>\</a\> and register\!

#### Step 2: Installing EGit

You will need to install the Git plugin for eclipse, EGit, in order to
upload code from eclipse projects. \<br /\>In eclipse, go to Help /
Install New Software

\<img alt='1.PNG' height='267' src='%ATTACHURLPATH%/1.PNG' width='334'
/\>

Open the eclipse Indigo repository

\<img alt='2.PNG' height='349' src='%ATTACHURLPATH%/2.PNG' width='441'
/\>

Select Collaboration / Eclipse EGit, Eclipse JGit, EGit Mylyn

\<img alt='3.PNG' height='551' src='%ATTACHURLPATH%/3.PNG' width='557'
/\>

Click \[Next\]\<br /\>Click \[Next\] and confirm the licence
agreement\<br /\>Restart eclipse and the EGit plugin should be installed

#### Step 3: Create a DSA Key in Eclipse

In order to be able to upload source code to github, you need to define
a secure key, which must be known both to your local eclipse
installation as well as the github service. Luckily, eclipse provides
all the tooling necessary to generate the appropriate key.\<br /\>Open
Menu Window/Preferences\<br /\>In the preferences, go to General/Network
Connections/SSH2\<br /\>On the SSH2 page, open the tab ‘Key Management’

\<img alt='4.PNG' height='269' src='%ATTACHURLPATH%/4.PNG' width='349'
/\>

\<br /\> \<br /\>Click on \[Generate DSA Key …\]\<br /\>At the bottom of
the page, enter a passphrase of your choosing

\<img alt='5.PNG' height='180' src='%ATTACHURLPATH%/5.PNG' width='389'
/\>\<br /\> \<br /\>Click \[Save Private Key …\]\<br /\>Save the key at
a location of your choosing (best in the location specified as your SSH2
home on under the tab General)

\<img alt='6.PNG' height='103' src='%ATTACHURLPATH%/6.PNG' width='390'
/\>

#### 

#### 

#### Step 4: Register DSA Key with Github[\<br /\>](GitHub)

Open the file you have saved in the previous step with a text editor
(e.g. Notepad on windows)\<br /\>Select the contents of the file (Ctrl +
A) and copy the complete text\<br /\>Go to the Github website
(<https://github.com>) and login\<br /\>On the top right of the screen,
click on ‘Account Settings’

\<img alt='7.PNG' height='304' src='%ATTACHURLPATH%/7.PNG' width='189'
/\>

\<br /\> \<br /\>On the left hand side of the account settings, click on
‘SSH Keys’

\<img alt='8.PNG' height='60' src='%ATTACHURLPATH%/8.PNG' width='545'
/\>\<br /\> \<br /\>Click on \[Add SSH key\]\<br /\>Provide an
appropriate title for your key (e.g. ‘EGit 3' )\<br /\>Paste the
contents from the text file containing your DSA key into the text box
‘Key’

\<img alt='9.PNG' height='172' src='%ATTACHURLPATH%/9.PNG' width='421'
/\>

Click \[Add Key\]

#### 

#### Step 5: Create Repository on Github[\<br /\>](GitHub)

In order to upload source code from a project in eclipse to Github, you
will need to create a Github repository.\<br /\>Go to Github homepage
(<https://github.com/>) and log in\<br /\>At the top right corner, click
on ‘Create a New Repo’

\<img alt='10.PNG' height='110' src='%ATTACHURLPATH%/10.PNG' width='291'
/\>\<br /\> \<br /\>Choose a repository name and description to your
liking and click \[Create Repository\]

\<img alt='11.PNG' height='438' src='%ATTACHURLPATH%/11.PNG' width='529'
/\>

#### 

#### \<br /\>Step 6: Import Github Repository into eclipse

Before you can link an existing eclipse project to a Github repository,
you must import the repository you have created on Github first. For
this:\<br /\>In eclipse, open Menu / Window / Show View / Other …

\<img alt='12.PNG' height='476' src='%ATTACHURLPATH%/12.PNG' width='474'
/\>\<br /\> \<br /\>Select Git / Git Repositories and click \[Ok\]

\<img alt='13.PNG' height='398' src='%ATTACHURLPATH%/13.PNG' width='285'
/\>

\<br /\> \<br /\>\<br /\>You might see a warning message such as the one
show below (even setting the environment variable did not help me to get
rid of the message, but everything seems to be working okay) – you can
confirm with \[Ok\]

\<img alt='14.PNG' height='180' src='%ATTACHURLPATH%/14.PNG' width='467'
/\>

\<br /\>You should have a new view ‘Git Repositories now’

Click on ‘Clone a Git repository’ within the new view

\<img alt='15.PNG' height='185' src='%ATTACHURLPATH%/15.PNG' width='351'
/\>

\<br /\> \<br /\>Now go back to <https://github.com> and to your newly
created Github repository\<br /\>Under your repository description, you
can get the URI for your project. Copy the text starting with ‘git@’
(make sure that SSH is selected)

\<img alt='16.PNG' height='83' src='%ATTACHURLPATH%/16.PNG' width='556'
/\>\<br /\> \<br /\>Go back to eclipse. You can paste the URI you have
just copied into the field ‘URI’\<br /\>Further select as Protocol
‘ssh’\<br /\>Click \[Finish\]

\<img alt='17.PNG' height='473' src='%ATTACHURLPATH%/17.PNG' width='461'
/\>

If asked to select a branch, select the ‘master’ branch\<br /\> \<br
/\>Git (in difference to subversion) allows storing a full blown
repository on your local machine rather than just a local copy of the
files. This requires to store all source you want to synchronize with
git at least twice on your local machine: one copy will be stored in the
clone of the remote git repository and another one will be stored in
your eclipse project.\<br /\>Hence, when you close the git repository
from github, you should define a repository location, which lies outside
the eclipse project you want to upload:\<br /\>Select one such location
and click \[Finish\]

\<img alt='18.PNG' height='506' src='%ATTACHURLPATH%/18.PNG' width='457'
/\>

Now you should have one ‘Git Repository’

\<img alt='19.PNG' height='118' src='%ATTACHURLPATH%/19.PNG' width='565'
/\>

#### 

#### \<br /\>Step 7: Link Eclipse Project with Github Repository

After you have created a local clone of the repository from Github, you
can link the eclipse project you would like to upload to this local
repository.\<br /\>Right click your eclipse project and select Team /
Share Project …\<br /\>Select ‘Git’ as Repository Type

\<img alt='20.PNG' height='250' src='%ATTACHURLPATH%/20.PNG' width='377'
/\>

\<br /\>Select under ‘Repository’ the repository you have cloned in the
previous step and click \[Finish\]

\<img alt='21.PNG' height='354' src='%ATTACHURLPATH%/21.PNG' width='567'
/\>

#### \<br /\>Step 8: Uploading Project Sources to Github[\<br /\>](GitHub)

After you have linked your project with the local clone of the Github
repository, you can ‘Commit’ all the source files in your existing
project to this repository. After you have committed the files to your
local repository, you can ‘Push’ them to the Github repository.

\<img alt='22.PNG' height='523' src='%ATTACHURLPATH%/22.PNG' width='512'
/\>

Write a beautiful commit message and click \[Commit\]

\<img alt='23.PNG' height='542' src='%ATTACHURLPATH%/23.PNG' width='562'
/\>

\<br /\>In the ‘Git Repositories’ view, open \<your repository\> /
Remotes / origin\<br /\>Right click on the second icon (with the red
arrow) and select ‘Push’

\<img alt='24.PNG' height='230' src='%ATTACHURLPATH%/24.PNG' width='563'
/\>

\<br /\>You should receive the results of the push, click \[Ok\] to
confirm

\<img alt='25.PNG' height='389' src='%ATTACHURLPATH%/25.PNG' width='559'
/\>

\<br /\> \<br /\>You can now go to Github and your project sources
should be displayed in your repository

\<img alt='26.PNG' height='250' src='%ATTACHURLPATH%/26.PNG' width='550'
/\>
\-- Main.OpeoluwaEweje - 14 Aug 2017

This page contains Github instructions to help new developers catch onto
getting the jUCMNav source code from Github. This Github instructions is
ordered in a step wise manner and should be followed sequentially.

### Connecting Eclipse with Github\<br /\>Steps to be taken:

1\) Sign Up for Github\<br /\>2) Installing EGit\<br /\>3) Create a DSA
Key in Eclipse\<br /\>4) Register DSA Key with Github\<br /\>5) Create
Repository on Github\<br /\>6) Import Github Repository into eclipse\<br
/\>7) Link Eclipse Project with Github Repository\<br /\>8) Uploading
Project Sources to Github[\<br /\>](GitHub)

#### 

#### Step 1: Sign Up for Github

That’s the easiest part, just go to \<a href='<https://github.com/>'
target='\_blank'\><https://github.com/>\</a\> and register\!

#### Step 2: Installing EGit

You will need to install the Git plugin for eclipse, EGit, in order to
upload code from eclipse projects. \<br /\>In eclipse, go to Help /
Install New Software

\<img alt='1.PNG' height='267' src='%ATTACHURLPATH%/1.PNG' width='334'
/\>

Open the eclipse Indigo repository

\<img alt='2.PNG' height='349' src='%ATTACHURLPATH%/2.PNG' width='441'
/\>

Select Collaboration / Eclipse EGit, Eclipse JGit, EGit Mylyn

\<img alt='3.PNG' height='551' src='%ATTACHURLPATH%/3.PNG' width='557'
/\>

Click \[Next\]\<br /\>Click \[Next\] and confirm the licence
agreement\<br /\>Restart eclipse and the EGit plugin should be installed

#### Step 3: Create a DSA Key in Eclipse

In order to be able to upload source code to github, you need to define
a secure key, which must be known both to your local eclipse
installation as well as the github service. Luckily, eclipse provides
all the tooling necessary to generate the appropriate key.\<br /\>Open
Menu Window/Preferences\<br /\>In the preferences, go to General/Network
Connections/SSH2\<br /\>On the SSH2 page, open the tab ‘Key Management’

\<img alt='4.PNG' height='269' src='%ATTACHURLPATH%/4.PNG' width='349'
/\>

\<br /\> \<br /\>Click on \[Generate DSA Key …\]\<br /\>At the bottom of
the page, enter a passphrase of your choosing

\<img alt='5.PNG' height='180' src='%ATTACHURLPATH%/5.PNG' width='389'
/\>\<br /\> \<br /\>Click \[Save Private Key …\]\<br /\>Save the key at
a location of your choosing (best in the location specified as your SSH2
home on under the tab General)

\<img alt='6.PNG' height='103' src='%ATTACHURLPATH%/6.PNG' width='390'
/\>

#### 

#### 

#### Step 4: Register DSA Key with Github[\<br /\>](GitHub)

Open the file you have saved in the previous step with a text editor
(e.g. Notepad on windows)\<br /\>Select the contents of the file (Ctrl +
A) and copy the complete text\<br /\>Go to the Github website
(<https://github.com>) and login\<br /\>On the top right of the screen,
click on ‘Account Settings’

\<img alt='7.PNG' height='304' src='%ATTACHURLPATH%/7.PNG' width='189'
/\>

\<br /\> \<br /\>On the left hand side of the account settings, click on
‘SSH Keys’

\<img alt='8.PNG' height='60' src='%ATTACHURLPATH%/8.PNG' width='545'
/\>\<br /\> \<br /\>Click on \[Add SSH key\]\<br /\>Provide an
appropriate title for your key (e.g. ‘EGit 3' )\<br /\>Paste the
contents from the text file containing your DSA key into the text box
‘Key’

\<img alt='9.PNG' height='172' src='%ATTACHURLPATH%/9.PNG' width='421'
/\>

Click \[Add Key\]

#### 

#### Step 5: Create Repository on Github[\<br /\>](GitHub)

In order to upload source code from a project in eclipse to Github, you
will need to create a Github repository.\<br /\>Go to Github homepage
(<https://github.com/>) and log in\<br /\>At the top right corner, click
on ‘Create a New Repo’

\<img alt='10.PNG' height='110' src='%ATTACHURLPATH%/10.PNG' width='291'
/\>\<br /\> \<br /\>Choose a repository name and description to your
liking and click \[Create Repository\]

\<img alt='11.PNG' height='438' src='%ATTACHURLPATH%/11.PNG' width='529'
/\>

#### 

#### \<br /\>Step 6: Import Github Repository into eclipse

Before you can link an existing eclipse project to a Github repository,
you must import the repository you have created on Github first. For
this:\<br /\>In eclipse, open Menu / Window / Show View / Other …

\<img alt='12.PNG' height='476' src='%ATTACHURLPATH%/12.PNG' width='474'
/\>\<br /\> \<br /\>Select Git / Git Repositories and click \[Ok\]

\<img alt='13.PNG' height='398' src='%ATTACHURLPATH%/13.PNG' width='285'
/\>

\<br /\> \<br /\>\<br /\>You might see a warning message such as the one
show below (even setting the environment variable did not help me to get
rid of the message, but everything seems to be working okay) – you can
confirm with \[Ok\]

\<img alt='14.PNG' height='180' src='%ATTACHURLPATH%/14.PNG' width='467'
/\>

\<br /\>You should have a new view ‘Git Repositories now’

Click on ‘Clone a Git repository’ within the new view

\<img alt='15.PNG' height='185' src='%ATTACHURLPATH%/15.PNG' width='351'
/\>

\<br /\> \<br /\>Now go back to <https://github.com> and to your newly
created Github repository\<br /\>Under your repository description, you
can get the URI for your project. Copy the text starting with ‘git@’
(make sure that SSH is selected)

\<img alt='16.PNG' height='83' src='%ATTACHURLPATH%/16.PNG' width='556'
/\>\<br /\> \<br /\>Go back to eclipse. You can paste the URI you have
just copied into the field ‘URI’\<br /\>Further select as Protocol
‘ssh’\<br /\>Click \[Finish\]

\<img alt='17.PNG' height='473' src='%ATTACHURLPATH%/17.PNG' width='461'
/\>

If asked to select a branch, select the ‘master’ branch\<br /\> \<br
/\>Git (in difference to subversion) allows storing a full blown
repository on your local machine rather than just a local copy of the
files. This requires to store all source you want to synchronize with
git at least twice on your local machine: one copy will be stored in the
clone of the remote git repository and another one will be stored in
your eclipse project.\<br /\>Hence, when you close the git repository
from github, you should define a repository location, which lies outside
the eclipse project you want to upload:\<br /\>Select one such location
and click \[Finish\]

\<img alt='18.PNG' height='506' src='%ATTACHURLPATH%/18.PNG' width='457'
/\>

Now you should have one ‘Git Repository’

\<img alt='19.PNG' height='118' src='%ATTACHURLPATH%/19.PNG' width='565'
/\>

#### 

#### \<br /\>Step 7: Link Eclipse Project with Github Repository

After you have created a local clone of the repository from Github, you
can link the eclipse project you would like to upload to this local
repository.\<br /\>Right click your eclipse project and select Team /
Share Project …\<br /\>Select ‘Git’ as Repository Type

\<img alt='20.PNG' height='250' src='%ATTACHURLPATH%/20.PNG' width='377'
/\>

\<br /\>Select under ‘Repository’ the repository you have cloned in the
previous step and click \[Finish\]

\<img alt='21.PNG' height='354' src='%ATTACHURLPATH%/21.PNG' width='567'
/\>

#### \<br /\>Step 8: Uploading Project Sources to Github[\<br /\>](GitHub)

After you have linked your project with the local clone of the Github
repository, you can ‘Commit’ all the source files in your existing
project to this repository. After you have committed the files to your
local repository, you can ‘Push’ them to the Github repository.

\<img alt='22.PNG' height='523' src='%ATTACHURLPATH%/22.PNG' width='512'
/\>

Write a beautiful commit message and click \[Commit\]

\<img alt='23.PNG' height='542' src='%ATTACHURLPATH%/23.PNG' width='562'
/\>

\<br /\>In the ‘Git Repositories’ view, open \<your repository\> /
Remotes / origin\<br /\>Right click on the second icon (with the red
arrow) and select ‘Push’

\<img alt='24.PNG' height='230' src='%ATTACHURLPATH%/24.PNG' width='563'
/\>

\<br /\>You should receive the results of the push, click \[Ok\] to
confirm

\<img alt='25.PNG' height='389' src='%ATTACHURLPATH%/25.PNG' width='559'
/\>

\<br /\> \<br /\>You can now go to Github and your project sources
should be displayed in your repository

\<img alt='26.PNG' height='250' src='%ATTACHURLPATH%/26.PNG' width='550'
/\>
