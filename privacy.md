---
layout: default
title: Privacy Policy — 夸父追車 HKTransit
---

# Privacy Policy

<p class="meta">Last updated: 25 December 2026 · Applies to: the 夸父追車 HKTransit applications for iPhone and Apple Watch, including their widgets and watch-face complications, and this page.</p>

## 1 Who we are

夸父追車 HKTransit (“夸父追車”, the “App”) is a Hong Kong public transport arrival-time and trip-planning application for iPhone and Apple Watch. It is created and provided by Elijah Wong (“we”, “us”, “our”), an individual developer. 夸父追車 is an independent app and is not affiliated with or endorsed by the Government of the Hong Kong Special Administrative Region, the Transport Department or any public transport operator. This Privacy Policy explains what information the App and this page do and do not process, and your rights in relation to it.

If you have any questions about this policy, contact us at [elijah.wong.esq@gmail.com](mailto:elijah.wong.esq@gmail.com).

## 2 What we do not collect

We have designed 夸父追車 so that we do not receive your information in the first place. In ordinary use, the App:

- requires no account — there is no sign-up, login or profile;
- contains no advertising, and no third-party analytics or tracking SDKs — we do not build usage profiles, we do not use cookies inside the App, and we do not sell or share personal data (we have none to sell or share);
- operates no server of its own — the favourites, settings and history you keep in the App are stored on your device and are never uploaded to a server operated by us.

The App does connect to the internet to obtain public transport data and map data, as described in sections 5 and 6. Those requests go directly from your device to the relevant public or third-party service, not to us. Walking routes used in trip planning are calculated on your device.

## 3 Where your data is stored

The information you create in the App stays on your device:

- **Favourites** — the stops and routes you save are stored in the App’s local data directory on your iPhone, together with a cached copy of the public stop and route catalogue (which the App refreshes about every 7 days).
- **Settings** — your appearance choice, the sort order of your favourites list, your emergency-traffic notification preference and whether you have dismissed the notification explanation card are stored locally in the App’s settings storage (UserDefaults).
- **Trip planner destination history** — when you choose a destination in the trip planner, its name, address description and coordinates are saved locally in UserDefaults so you can pick it again. Up to the 12 most recent destinations are kept. Choosing “current location” as a destination is not recorded. You can delete this history at any time with the “清除” (Clear) button in the planner.
- **Shared storage for widgets and Apple Watch** — to show your favourites in the iPhone widgets, the Apple Watch app and watch-face complications, the App copies your favourites (including each stop’s name, route and stop coordinates), your pinned or chosen stop and your favourite display mode into a shared storage area on your device (an App Group) that only the App, its widgets and its watch app can read. When automatic “nearby fastest” display is used, the widgets and watch may also keep the most recent location they read, with its time, in this shared storage, and use it for up to 15 minutes if a new location is not available.
- **Boarding and alighting footprints** — when a ride is recorded, the App saves the boarding or alighting stop, the route, the time, and the stop coordinates in a file in the App’s documents folder on your iPhone. These records stay on your device and are used to show your footprint history and which stops you have already visited. You can delete an individual record, or clear all footprint records, in the App.
- **Map files** — map overlay data used to draw the map is kept in the App’s temporary folder.

None of this information is uploaded to a server operated by us.

You control this information. You can remove individual favourite stops in the App, clear the destination history in the planner, delete or clear boarding and alighting footprint records, and change or reset settings. Deleting the App from your iPhone removes its local cache, favourites, history, footprint records and settings. Data synced to Apple Watch is removed when you delete the watch app or clear its storage.

## 4 Location

Location is optional. If you allow it, the App uses your location for these purposes:

- finding nearby stops and showing nearby stops on the map;
- using your current location as the starting point in the trip planner;
- sorting your favourites by distance;
- in automatic “nearby fastest” mode, choosing the favourite stop near you (within about 500 metres) whose next departure is soonest;
- finding the nearest stop where you can board a saved route; and
- after you board and choose an alighting reminder, checking your position near the expected alighting time.

The Apple Watch app and watch-face complications, and the iPhone widgets that support automatic mode, may also read the location while in use when automatic “nearby fastest” display is turned on. Widgets read location only where you have allowed the App’s location to be used by widgets.

Your location is used on your device to work out distances and nearby stops. It is not sent to us. The alighting reminder normally uses the trip’s time estimate. It checks location about 8 minutes before the estimated alighting time, and about once a minute during the last 5 minutes. If you allow background location, those checks can continue while the App is not in the foreground. If location is unavailable, the reminder keeps using the time estimate. Location checks stop when the ride ends.

If location permission is not granted, location cannot be obtained, or you are outside Hong Kong, nearby stops and the map use Mong Kok as a default position; automatic favourite display falls back to your chosen stop; sorting by distance keeps the default order; and a saved route uses the last stop or the starting stop of that direction, rather than treating Mong Kok as your location. You can turn location permission off at any time in the iOS or watchOS Settings app.

## 5 Network requests for transport data

To show arrival times, routes, stops and traffic information, the App sends requests directly from your device to Hong Kong government open-data services and public operator sources, including:

- data.etabus.gov.hk and rt.data.gov.hk (Kowloon Motor Bus, Long Win Bus, Citybus, New Lantao Bus, MTR and Light Rail arrival data);
- data.etagmb.gov.hk (green minibus data);
- opendata.mtr.com.hk (MTR open data);
- static.data.gov.hk (Transport Department route, ferry and tramway datasets);
- mapapi.hkmapservice.gov.hk (the government spatial data platform);
- www.td.gov.hk and resource.data.one.gov.hk (Transport Department special traffic news and tunnel journey times); and
- www.hkkfeta.com, www.sunferry.com.hk and www.starferry.com.hk (ferry arrival and timetable data).

The Apple Watch app and the widgets make the same kind of requests to the relevant arrival-time sources to refresh the stops they display. These requests ask for public transport information, such as a route or stop identifier. They do not include your favourites list as such, and they do not include an account, because the App has none. Like any internet request, they carry ordinary connection information, such as your IP address, which the service receiving the request can see and may log under its own privacy practices.

The App may also refresh Transport Department traffic news in the background, using the background refresh scheduled by iOS, so that emergency traffic notifications can be shown.

## 6 Maps, place search and walking routes

- **Map tiles and fonts** — the map is drawn with the open-source MapLibre library. Map tiles and map fonts are loaded from OpenFreeMap (tiles.openfreemap.org), which receives ordinary connection information such as your IP address when the map loads.
- **Place search** — when you search for a starting point or destination in the trip planner, the App first searches the stop catalogue stored on your device, and also sends the text you type to Apple Maps search (Apple’s MapKit) to find places in Hong Kong. Apple handles that search under [Apple’s Privacy Policy](https://www.apple.com/legal/privacy/).
- **Walking routes** — walking distance, transfer walks and the three-dimensional walking path in trip planning are calculated on your device, using the pedestrian network bundled with the App. That network covers footbridges, tunnels, indoor mall passages, lifts, escalators and stairs, and supports the “fastest walk”, “sheltered” and “step-free” preferences. This calculation does not send your start and end coordinates to a walking-route service. If a real walking path cannot be found, the App does not replace it with a straight-line distance. Only if you tap “步行導航” (walking directions) to open that walking section in Apple Maps are those coordinates passed to Apple Maps. Apple handles Apple Maps under [Apple’s Privacy Policy](https://www.apple.com/legal/privacy/).
- **Toilets** — public toilet and mall toilet information shown on the map comes from a list bundled with the App. Looking up those toilets does not send your location to us.

## 7 Notifications

Notifications are optional and are created locally on your device. There is no push-notification server operated by us. If you allow notifications and keep “接收緊急交通消息” (receive emergency traffic news) turned on, the App checks Transport Department special traffic news and shows a local notification for new emergency notices, limited to road incidents, strong-wind management, or notices whose content is marked as urgent. The App stores locally whether this preference is on and identifiers of notices already shown, so the same notice is not shown twice. Ride tracking and alighting reminders can also show local notifications, including on the Lock Screen and in the Dynamic Island. These notifications are created on your device. You can turn the preference off in the App’s settings, decline the permission, or turn notifications off later in iOS Settings.

## 8 Apple Watch and widgets

Your favourites, pinned or chosen stop and favourite display mode are sent from your iPhone to your paired Apple Watch using Apple’s WatchConnectivity, which transfers data directly between your own paired devices. The iPhone widgets read the same information from the shared App Group storage on your iPhone. The watch app, complications and widgets then request arrival times from the public sources listed in section 5, and may read location as described in section 4. None of this information is sent to us.

## 9 Information handled by the App Store

夸父追車 is distributed through Apple’s App Store. When you download the App, that transaction is handled by Apple under [Apple’s Privacy Policy](https://www.apple.com/legal/privacy/), and not by us. We never see or receive your name, Apple ID, email address or payment details. The App is free, with no in-app purchases.

Apple (through App Store Connect) may make available to us limited reports such as aggregated download figures and — only where you have chosen to share diagnostics with developers — anonymised or aggregated app analytics and crash reports. Where any such information reaches us it is aggregated and not intended to identify you, and we use it only to understand overall download numbers and to fix problems in the App.

## 10 Third-party components

The App uses the open-source MapLibre library to display the map; as described in section 6, map tiles and fonts are loaded from OpenFreeMap. Typefaces used for the App’s interface are bundled with it. The App relies on Apple system frameworks, including Core Location, MapKit, UserNotifications, WidgetKit and WatchConnectivity. The public data sources and map services described above are operated by third parties and handle requests under their own practices. If a future version of the App introduces any feature that would transmit your data to us or use it for a new purpose, we will update this policy and, where appropriate, ask for your consent before that feature is used.

## 11 This page

This page is published on GitHub Pages to provide the App’s privacy policy. We do not add analytics, advertising or cookies of our own to it. Like any website, GitHub, which hosts and serves this page, may record standard technical logs (such as your IP address and browser type) for security and reliability, under [GitHub’s Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

If you email us, your message goes straight to our inbox and is used only to respond to you.

## 12 Security

Because the information you keep in the App stays on your own devices, its security depends primarily on the security of those devices. We recommend keeping iOS and watchOS up to date and protecting your iPhone with a strong passcode, Face ID or Touch ID. Requests made by the App to transport and map services are sent over encrypted HTTPS connections where those services support it.

## 13 Children

夸父追車 is a general transport information tool. It is not directed to children, and we do not knowingly collect personal data from children. As explained above, we do not knowingly collect personal data from anyone through the App.

## 14 Your rights under the Personal Data (Privacy) Ordinance

This policy is provided having regard to the Personal Data (Privacy) Ordinance (Cap. 486) of Hong Kong (the “PDPO”). Under the PDPO you generally have the right to ask whether we hold personal data about you, to access and correct that data, and to know our data-handling policies and practices.

In practice, we do not maintain any database of personal data about users of the App, so in most cases there is no personal data held by us to access or correct. The favourites, history and settings held on your device can be viewed, changed or deleted by you in the App, as described in section 3. If you nevertheless send us information — for example, by emailing us for support — we will use it only to respond to you, keep it no longer than necessary for that purpose, and not use it for direct marketing. You can exercise your rights, or ask any privacy question, by contacting us at [elijah.wong.esq@gmail.com](mailto:elijah.wong.esq@gmail.com); we may need to verify your identity before responding.

## 15 Changes to this policy

We may update this policy from time to time — for example, if the App changes or the law changes. When we make a material change, we will update the “Last updated” date above, and the privacy policy shown inside the App may also be updated. Your continued use of the App after an update takes effect means you accept the updated policy.

## 16 Governing law & Jurisdiction

This Privacy Policy is governed by and construed in accordance with the laws of the Hong Kong Special Administrative Region. Any disputes arising from this policy will be subject to the non-exclusive jurisdiction of the Hong Kong courts.

## 17 Contact Information

For any question about this Privacy Policy or your data, contact:

Elijah Wong · [elijah.wong.esq@gmail.com](mailto:elijah.wong.esq@gmail.com)

<p class="meta">© 2026 夸父追車 HKTransit · Elijah Wong. All rights reserved.</p>
