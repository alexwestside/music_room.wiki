/home/comp/PycharmProjects/pdfreader/venv/bin/python /home/comp/PycharmProjects/pdfreader/main.py
/home/comp/PycharmProjects/pdfreader/venv/lib/python3.6/site-packages/requests/__init__.py:80: RequestsDependencyWarning: urllib3 (1.22) or chardet (2.3.0) doesn't match a supported version!
  RequestsDependencyWarning)

*Music Room

Music, Collaboration and Mobility with Deezer

42 Sta ff pedago@staff.42.fr
Deezer school@deezer.com

Summary: Creating a complete mobile solution around music and music
the user experience. This topic was realized in collaboration with Deezer.

Deezer for Android / Deezer for iOS


Contents

2
2
2

3

4
4
4

5
5
6
6
7
7
8
8
8
9
9
9

10
10
10
10
11

12
12
12

I

II

III

IV

Preamble

The musical experience . . . . . . . . . . . . . . . . . . . . . . . . . .
The adventure Deezer. . . . . . . . . . . . . . . . . . . . . . . . . . . . .

objectives

General instructions

Instructions related to the software architecture. . . . . . . . . . . . . . . . .
Guidelines related to the mobile experience. . . . . . . . . . . . . . . . . . .

I.1
I.2

III.1
III.2

Mandatory part

IV.1
IV.2

User. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
IV.2.1 Music Track Vote. . . . . . . . . . . . . . . . . . . . . . . . . . .
IV.2.2 Music Control Delegation. . . . . . . . . . . . . . . . . . . . . .
IV.2.3 Music Playlist Editor. . . . . . . . . . . . . . . . . . . . . . . . .
Server . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
IV.3
API. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
IV.4
Mobile app
. . . . . . . . . . . . . . . . . . . . . . . . . . . .
IV.5
IV.6
Securing. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
IV.7 Increase in load. . . . . . . . . . . . . . . . . . . . . . . . . . . . .
IV.8
Agility, quality and continuous integration. . . . . . . . . . . . . . . . . .

V

VI

V.1
V.2
V.3
V.4

VI.1
VI.2

Bonus part

Multi-platform support. . . . . . . . . . . . . . . . . . . . . . .
Re fl ection around IoT. . . . . . . . . . . . . . . . . . . . . . . . .
O ff re Free vs. O ff er Paying. . . . . . . . . . . . . . . . . . . . .
O ffl ine Mode. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

Rendering and peer-evaluation

Rendered. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
Evaluation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

1


Chapter I
Preamble

I.1 The musical experience

The "consumption" of music is a personal experience that everyone lives with

way :

• By surrounding yourself with everyday music,
• By enjoying music during moments shared with friends,
• Using music to isolate or concentrate,
• By swearing only by live, concerts or festivals.

I.2 The Deezer adventure

Deezer is a French company created in 2007 from a passion for music
and a problematic of the founder to share this music with his friends. It is
from the previous findings that society is now orienting its o ff res and
of its product to appeal to the greatest number. In a few digits,
Deezer in 2016 is more than:
• 100 million playlists,
• 40 million titles,
• 6 million paying users,
• 700 servers,
• 180 countries,
• 2.5 petabytes of data.

Deezer also has a very strong Business (B2B) activity through contracts
with many operators and partners such as Sonos, Orange,
Vodafone, Bose, Bang & Olufsen, Apple, Google. Each of these agreements is specific
and ensures the growth of the number of users who can
product. The Deezer API and SDKs are key mechanisms to achieve
integrations with these partners.

2


Chapter II
objectives

The objective of this project is to address all the concepts necessary for the creation
a mobile, connected and collaborative application taking into account the constraints
of a real product.

You will have to think about the client / server architecture of your solution, make some
choice for storage of your data, de fi ning an API that will serve as a communication channel
communication between your server and your customers, anticipating the problems of
charging and securing, and learning to work with third-party techno third-party
by integrating external SDKs.

The topics are many, so it is advisable to divide the tasks within your

project team.

The following services will need to be implemented:
• Music Track Vote - Live generation of music series by vote,
• Music Control Delegation - Delegation of the control of listening.
• Music Playlist Editor - Editing of multiple playlists in real time,

To register for this project, validate the First Internship is mandatory. However,
depending on which part you are interested in, we recommend that you also validate these projects:

• Mobile part - ft_hangout and / or Swifty Companion
• Backend Party - Hypertube and / or Friends with Benefits

3


Chapter III
General instructions

III.1 Software architecture guidelines

There is no constraint on the strategy or language to use for the back end:
it's up to you to measure the benefits of the di ff erent technologies available and the identi-
to fi nd the solutions that seem to you to be advantageous compared to the expectations of the project. he
must be able to defend these choices.

You do not have to bookstore that you have not written by yourself
in your repository. The dependencies of your project must be able to be downloaded
automatically from a clone in your repository using Makefile or Meta
similar canisms.

III.2 Guidelines related to the mobile experience

The mobile application must be implemented for Android and / or iOS.
You can very well develop your native application (Android SDK, UIKit, Xa-
marine) or use a hybrid framework (React Native, Ionic ...).
The user must be able to perform all actions from the mobile application.

4


Chapter IV
Mandatory part

IV.1 User

When the user starts the application for the first time, he must create an account
from the application. He must have the choice between creating an account with mail / password or
with a social account (Facebook or Google).

Once the user has created their account on your platform, the application must
allow you to attach your Deezer account and also at least one other social account
additional (Facebook or Google)

In his account, the user must be able to indicate and keep up to date:
• its public information,
• his information restricted to his friends,
• his private information,
• his musical preferences.

If the user creates his account with mail / password, the application
must validate the email and propose to the user to
reset your password if you lose your password.

5


Music Room

Music, Collaboration and Mobility with Deezer

IV.2 Services

From the application the user must have access to at least 2 of the following 3 features:
vantes, ie. Music Track Vote, Music Playlist Editor and Music Control Delegation.

IV.2.1 Music Track Vote

Live generation of music sequence by vote.

People are gathered in a place with music (evening, event ...).
Your service should allow everyone to suggest or vote for one of the next
tracks that will be integrated into the current playlist. If a track gets a lot of votes,
she can go up in the list to be played sooner.

Visibility management (Public / Private) must be integrated into the service:
• By default, your event is public.
• All users can find your event and vote, if your event
• Only invited users can find the event and vote, if your event

is public.

is private.

Rights management must be integrated into the service:
• By default, everyone can vote.
• Only invited guests will be able to vote, if the right rights are set.
• Only people located at a particular place during a time slot
speci fi c (for example, between 4 pm and 6 pm) will be able to vote, if the rights are
set.

Be careful to pay particular attention to the management of
competition issues: for example, if several people
vote for different tracks or for the same track within a
playlist.

6


Music Room

Music, Collaboration and Mobility with Deezer

IV.2.2 Music Control Delegation

Delegation of the control of listening.

Rights management needs to be integrated into the service. It must be specific to each
device that the user attaches to his account. The user can decide to delegate the
control to one or more friends.

IV.2.3 Music Playlist Editor

Editing multiple playlists in real time.

Collaborate with your friends or people who share a common interest
musical on the composition of playlists in real time. Users have the opportunity to
sibility to create original radios.

Visibility management (Public / Private) must be integrated into the service:
• By default, a playlist is public.
• All users can find and consult it, if the playlist is referenced
• Only invited users can find and view the playlist, if the playlist

as public.

is referenced as private.

Rights management must be integrated into the service:
• By default, everyone can edit the playlist.
• Only invited users can edit the playlist, if the right rights are set.

Be careful to pay particular attention to the management of
competition issues: for example, if several people
move different tracks or the same track within a playlist.

7


Music Room

Music, Collaboration and Mobility with Deezer

IV.3 Server

All service data must be stored back-end. The back end is the
repository, it is he who owns and represents "the true truth". You have the possibility
to use the technology and frameworks you want (php, nodejs, golang, fi re-
basis, etc.).

IV.4 API

The API will be the access point for all applications at your back end. of the
developers will rely on your API to integrate it into a variety of contexts,
cumentation of this API is therefore paramount and the first developers to use it,
it's you. This reference documentation of the API must present the methods, inputs
and outputs. It can be auto-generated, for example with Swagger.

We advise you to build an API that is based on the REST principles but
other principles exist (new trends are emerging every day). You must
in any case you can justify your choice and explain its characteristics.

We advise you to use JSON as an exchange format with the API
but other formats exist. In any case, you must be able to justify your choice
and explain its characteristics.

IV.5 Mobile Application

Applications should only be "remote controls" of the back-end and the address of the

Back-end must be able to be con fi gured at the application level for testing purposes.

Support for authentication via a social service (Facebook or Google) must be

integrated in the mobile application. Resources are available at: developers.facebook.com
and developers.google.com.

A Deezer SDK must be integrated into the mobile application. Android versions
and iOS Deezer SDK rely on the Deezer API and integrate the adapted audio player
at the platform. They are available on: developers.deezer.com

In non-authenticated mode, the Deezer API and SDK provide unrestricted access
transfer to catalog metadata, artists, albums and music tracks. In mode
they allow you to manipulate data, playlists and user preferences
logged.

8


Music Room

Music, Collaboration and Mobility with Deezer

IV.6 Security

An authenticated user on your solution must have access to his data but not
to other users' data. You must predict malicious behavior
(brute force of your API, session theft, etc.) but we do not expect your API to be
impenetrable:

• you need to integrate mechanisms to protect your users,
• You must identify other risks and be able to explain the appropriate protections.

Logs must be generated at the backend for any actions performed by
mobile applications. Mobile applications must be able to be identi fi ed by the
server :

• Platform (Android, iOS, etc.),
• Device (iPhone 6G, iPad Air, Samsung Edge, etc.),
• Application Version.

IV.7 Increase in load

You must be able to estimate the load that your API and your
back end, ie justi fi er and measure the number of users who can use
multaneously your 3 services. For example, you can use AB (Apache Benchmark),
Gatling, Siege, Tsung, JMeter.

Do not forget to specify the server characteristics (CPU, RAM, Cloud or Premise,
etc.). It is expected that the maximum number of users will remain consistent with the
choice of the platform ie. a few dozen for a Raspberry and a few thousand for
an entry-level server.

IV.8 Agility, quality and continuous integration

The layers and features to be implemented as part of this project are
needless to work in a team. We advise you to organize
to work in agile mode, knowing how to challenge your choices and priorities and
set up unit tests speci fi c to each layer.

9


Chapter V
Bonus part

The bonuses that we suggest here correspond to real problems and

business to take into account the case of mobile applications.

V.1 Cross-platform support

Once you have a server and a functional API you have the option to
make your services available through different platforms. You already support
now normally a mobile platform (Android or iOS) as part of this
bonus you can also make your service available on the web in
ponsive "to fit all screen sizes.

Depending on your technological choices, web support may require rewriting

more or less completely your customer code.

V.2 Re fl ection around IoT

You can integrate a mechanism like beacons on your event. for example
when people arrive near a public event registered on your
service, they automatically receive information about the event, access, types
music, etc.

V.3 O ff re Free vs. Paying O ff er

Web solutions and mobile applications available today
often the user has to choose between a free but limited quality o ff er and one or
several more complete paid bills. This is particularly the case of the product Deezer
which has a Freemium o ff er, a Premium o ff er and an Elite o ff er.

The purpose of this bonus is to integrate this type of logic into your application. It will be
then allow your users to switch between 2 o ff res you will have
de fi ned beforehand. Some features of your application (eg Music
Playlist Editor) should only be accessible to users who have subscribed to
your fee.

10


Music Room

Music, Collaboration and Mobility with Deezer

V.4 O ffl ine Mode

The objective of this bonus is to set up a mechanism allowing the user
to take advantage of the application in times when it does not have a network, for example
in transport - this is called "offline mode". In this case, the quality of
the experience and possibilities offered by the services may be different.

In the case of an effective use of the application, synchronization is to be expected.

Beware of the problems that come with timing mechanisms:

• Management of con fl icts and competition,
• Management of obsolete data on the mobile application side.

Offline mode support is interesting in 2016 because the
Connectivity is not optimal everywhere, but it can change
with the evolution of mobile covers and broadband offers.

11


Chapter VI
Rendering and peer-evaluation

VI.1 Render

Make your work on your GIT repository as usual: only the present work

on your deposit will be assessed in defense.

VI.2 Evaluation

The quality of the thought process and the originality of the proposed experience must be

considered positively.

12



Process finished with exit code 0

