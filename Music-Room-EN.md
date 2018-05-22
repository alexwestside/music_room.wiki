Chapter II

Objectives

The objective of this project is to address all the concepts needed to create a mobile, connected and collaborative application taking into account the constraints of a real product.

You will have to think about the client / server architecture of your solution, make choices for the storage of your data, define an API that will serve as a communication channel between your server and your customers, anticipate the problems of scalability and secure, and learn to work with third-party techno third-party by integrating external SDKs.

The topics are numerous, so it is advisable to divide the tasks within your project team.

The following services will need to be implemented:
• Music Track Vote - Live generation of music series by vote,
• Music Control Delegation - Delegation of the control of listening.
• Music Playlist Editor - Editing of multiple playlists in real time,

To register for this project, validate the First Internship is mandatory. However, depending on which part you are interested in, we recommend that you also validate these projects:

• Mobile part - ft_hangout and / or Swifty Companion
• Backend Party - Hypertube and / or Friends with Benefits

Chapter III
General instructions

III.1 Software architecture guidelines

There is no constraint on the strategy or the language to be used for the back end: it is up to you to measure the advantages of the various available technologies and to identify solutions that seem advantageous to you compared to project expectations. It will be necessary to be able to defend these choices.

You must not commit a bookstore that you have not written by yourself in your repository. The dependencies of your project must be able to be downloaded automatically from a clone of your repository using Makefile or similar mechanisms.

III.2 Guidelines related to the mobile experience

The mobile application must be implemented for Android and / or iOS. You can develop your application natively (Android SDK, UIKit, Xamarin) or use a hybrid framework (React Native, Ionic ...). The user must be able to perform all actions from the mobile application.

Chapter IV
Mandatory part

IV.1 User

When the user starts the application for the first time, he must create an account from the application. He must have the choice between creating an account with mail / password or with a social account (Facebook or Google).

Once the user has created their account on your platform, the app must allow them to attach their Deezer account and also at least one additional social account (Facebook or Google).

In his account, the user must be able to indicate and keep up to date:

• its public information,
• his information restricted to his friends,
• his private information,
• his musical preferences.

[warning] If the user creates his account with mail / password, the application must impose the validation of the email and offer the user to reset his password in case of loss of it.

IV.2 Services

From the application the user must have access to at least 2 of the following 3 features, ie. Music Track Vote, Music Playlist Editor and Music Control Delegation.

IV.2.1 Music Track Vote

[idea] Live generation of music sequence by vote.

People are gathered in a place with music (evening, event ...). Your service should allow everyone to suggest or vote for one of the next tracks that will be integrated into the current playlist. If a track gets a lot of votes, it can go up in the list to be played sooner.

Visibility management (Public / Private) must be integrated into the service:
• By default, your event is public.
• All users can find your event and vote, if your event is public.
• Only invited users can find the event and vote, if your event is private.


Rights management must be integrated into the service:
• By default, everyone can vote.
• Only invited guests will be able to vote, if the right rights are set.
• Only people located in a particular place during a specific time slot (for example, between 4pm and 6pm) will be able to vote, if the right rights are set.


[warning] Be careful to pay particular attention to the management of competition issues: for example if several people vote for different tracks or for the same track within a playlist.

IV.2.2 Music Control Delegation

[idea] Delegation of the control of listening.

Rights management needs to be integrated into the service. It must be specific to each device that the user attaches to his account. The user can decide to delegate control to one or more friends.


IV.2.3 Music Playlist Editor

[idea] Editing multiple playlists in real time.

Collaborate with your friends or people who share a common interest
musical on the composition of playlists in real time. Users have the opportunity to
to create original radios.

Visibility management (Public / Private) must be integrated into the service:

• By default, a playlist is public.
• All users can find and consult it, if the playlist is referenced as public.
• Only invited users can find and view the playlist, if the playlist is referenced as private.
Rights management must be integrated into the service:
• By default, everyone can edit the playlist.
• Only invited users can edit the playlist, if the right rights are set.

[warning] Be careful to pay particular attention to the management of competition issues: for example if several people move different tracks or the same track within a playlist.


IV.3 Server

All service data must be stored back-end. The back end is the repository, it is he who owns and represents "the true truth". You can use the technology and frameworks you want (php, nodejs, golang, firebase, etc.).

IV.4 API

The API will be the access point for all applications at your back end. Developers will rely on your API to integrate it in various contexts, the documentation of this API is essential and the first developers to use it, you are. This reference documentation of the API must present the methods, inputs and outputs. It can be auto-generated, for example with Swagger.

We advise you to build an API based on the REST principles, but other principles exist (new trends are emerging every day). In any case, you must be able to justify your choice and explain its characteristics.

We advise you to rely on JSON as an exchange format with the API but other formats exist. In any case, you must be able to justify your choice and explain its characteristics.

IV.5 Application mobile

Applications should only be backend remotes and the backend address should be configurable at the application level for testing purposes.

Support for authentication via a social service (Facebook or Google) must be integrated into the mobile application. Resources are available at developers.facebook.com and developers.google.com.

A Deezer SDK must be integrated into the mobile application. The Android and iOS versions of the Deezer SDK rely on the Deezer API and integrate the appropriate audio player for the platform. They are available on: developers.deezer.com

In unauthenticated mode, the Deezer API and SDK provide unrestricted access to catalog metadata, artists, albums, and music tracks. In authenticated mode, they allow to manipulate the data, playlists and preferences of the connected user.

IV.6 Security

An authenticated user on your solution must have access to his data but not to the data of other users. You have to predict the malicious behavior (gross force of your API, session theft, etc.) but we do not expect that your API is impenetrable:

• you need to integrate mechanisms to protect your users,
• You must identify other risks and be able to explain the appropriate protections.

Logs must be generated at the back end for any actions performed by mobile applications. Mobile applications must be able to be identified by the server:

• Plateforme (Android, iOS, etc.),
• Device (iPhone 6G, iPad Air, Samsung Edge, etc.),
• Application Version.

IV.7 Increase in load

You must be able to evaluate the load that can support your API and your back-end, ie justify and measure the number of users who can simultaneously use your 3 services. For example, you can use AB (Apache Benchmark), Gatling, Siege, Tsung, JMeter.

Do not forget to specify the server characteristics (CPU, RAM, Cloud or Premise, etc.). It is expected that the maximum number of users will remain consistent with the choice of the ie platform. a few dozen for a Raspberry and a few thousand for an entry-level server.

IV.8 Agility, quality and continuous integration

The layers and functionalities to implement in this project are numerous and require teamwork. We advise you to organize to work in agile mode, to know how to question your choices and priority and to set up unit tests specific to each layer

Chapter V
Bonus part

The bonuses that we suggest here correspond to real and business issues to take into account the case of mobile applications

V.1 Cross-platform support

Once you have a server and a functional API you have the opportunity to make your services available through different platforms. You already normally support a mobile platform (Android or iOS) as part of this bonus you can also make available your service on the web in "responsive" mode to adapt to all screen sizes.

Depending on your technological choices, web support may require rewriting more or less completely your customer code.

V.2 Reflection around the IoT

You can integrate a mechanism like beacons on your event. For example, when people arrive near a public event recorded on your service, they automatically receive information about the event, access, types of music, etc.

V.3 Free Offer vs. Paid Offer

The web solutions and mobile applications proposed nowadays very often allow the user to choose between a free offer of quality but limited and one or more paid offers more complete. This is particularly the case of the product Deezer which has a Freemium offer, a Premium offer and an Elite offer.

The purpose of this bonus is to integrate this type of logic into your application. It will then be a question of allowing your users to be able to switch between 2 offers which you will have defined beforehand. Some features of your application (eg Music Playlist Editor) will need to be accessible only to users who have subscribed to your paid offer.

V.4 Offline Mode

The objective of this bonus is to set up a mechanism allowing the user to benefit from the application in times when he has no network, for example in transport - it is called "offline mode" ".

In this case, the quality of the experience and the possibilities offered by the services may be different. In the case of an offline use of the application, a synchronization is to be expected. Beware of the problems that come with timing mechanisms:

• Conflict and competition management,
• Management of obsolete data on the mobile application side.

The support of the offline mode is interesting in 2016 because the connectivity is not optimal everywhere, but it can change with the evolution of mobile covers and high-speed offers.

Chapter VI
Rendering and peer-evaluation

VI.1 Render

Make your work on your GIT depot as usual: only the work present on your deposit will be evaluated in defense.

VI.2 Evaluation

The quality of the thought process and the originality of the proposed experience must be considered positively