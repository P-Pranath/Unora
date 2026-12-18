<p align="center">
  <img src="./Images/logo.png" alt="Unora – Some things are worth waiting for" width="200"/>
</p>

<h1 align="center">Unora App</h1>

<p align="center">
  <a href="../README.md">Startup story</a> &nbsp;&middot;&nbsp;
  <a href="./Frontend/">Mobile frontend</a> &nbsp;&middot;&nbsp;
  <a href="./Backend/">Backend API</a> &nbsp;&middot;&nbsp;
  <a href="../Unora-Website-live/">Launch website</a>
</p>

## Application architecture

Unora pairs a React Native mobile client with a Go API. The product design follows a pair from anonymous discovery through mutual interest, daily check-ins, and gradual reveals. The [user flow](./Documents/Unora_UserFlow_Logic.md) describes how those steps fit together.

| Area | Where to start |
| --- | --- |
| [Mobile frontend](./Frontend/) | [App.tsx](./Frontend/App.tsx) renders the onboarding carousel. The [frontend guide](./Frontend/README.md) covers the app structure and local setup. |
| [Backend API](./Backend/) | The [backend guide](./Backend/README.md) covers the service architecture, infrastructure, and startup commands. |
| [Product requirements](./Documents/Unora_PRD.md) | Read the intended behavior and scope of the product. |
| [Design system](./Documents/Unora_DesignSystem.md) | Compare the visual guidelines with the [mobile theme](./Frontend/src/theme/) and [screen designs](./Documents/UI%20Screens/). |

## Running the project

The mobile client and API have separate setup steps. Start with the guide for the component you want to run. In this snapshot, the mobile app stops at onboarding. The [public website](../Unora-Website-live/) runs independently and handles waitlist signups.

<p align="center">
  <img src="./Images/Caveat.png" alt="Unora – Some things are worth waiting for" width="2000" height="300"/>
</p>

