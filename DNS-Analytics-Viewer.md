An Android application for viewing details about DNS queries your device is sending (a.k.a. what websites you or apps are connecting to).

## Motivation
Users are often unaware of their own privacy on the internet. The DNS is a classic example as queries are sent in plaintext for nearly every website the user or their apps visit. This information is potentially sensitive as users may not wish for others to know what websites they visit or what apps they use. Anyone located between the device and DNS server can read and log these queries, such as an ISP, the government, or the WiFi provider (coffee shop, university, etc.).

The purpose of this app is to help users visualize the information their phone is exposing. The app would show statistics and graphs about what websites the device connects to. The app could also offer suggestions for users to minimize data leaks such as using encrypted DNS.

## Work Involved
* creation of VPN on Android - this is necessary to intercept/log packets, officially supported so shouldn't be too hard
* parsing of packets into data - likely that libraries already exist, if not think 324
* storing data in some form - i.e. a DB. Preferably everything is done locally since the data is potentially sensitive
* data visualization - graphs, stats, etc. for user to understand data. Extra challenge of working with a mobile interface
* filtering - time permitting, an advanced feature could allow the user to filter the data by date, location, etc.

## Example
I use a DNS resolver called NextDNS to block ads, but it also provides some analytics. See here for an example of what the app could look like: https://i.imgur.com/mqrNBc7.png (you can already tell which apps I use a lot)

## Interested Individuals 
1. Jacob Davis (author of page)