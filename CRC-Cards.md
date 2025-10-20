<html><head></head><body><h1>LuckySpot - Object-Oriented Analysis (CRC Cards)</h1>
<h2>Most Important Classes - Core System</h2>
<hr>
<h2>1. Model Classes (Domain Objects)</h2>
<h3>Event</h3>

Responsibilities | Collaborators
-- | --
Keep event name |  
Keep event description |  
Keep event date/time |  
Keep event location |  
Keep event price |  
Keep event capacity |  
Keep registration start date/time |  
Keep registration end date/time |  
Keep waiting list limit (optional) |  
Keep event poster URL |  
Keep event status (open, closed, completed) |  
Keep QR code URL |  
Keep organizer ID |  


<hr>
<h2>Summary</h2>
<h3>Total Core Classes: 30</h3>
<p><strong>Model Classes (2):</strong></p>
<ul>
<li>Event</li>
<li>Profile</li>
</ul>
<p><strong>View Classes / Activities (8):</strong></p>
<ul>
<li>HomeActivity</li>
<li>EventDetailsActivity</li>
<li>QRScannerActivity</li>
<li>CreateEventActivity</li>
<li>EventManagementActivity</li>
<li>WaitingListActivity</li>
<li>InvitationActivity</li>
<li>(Admin activities omitted for brevity - can add if needed)</li>
</ul>
<p><strong>Controller Classes (7):</strong></p>
<ul>
<li>EventController</li>
<li>WaitingListController</li>
<li>LotteryController</li>
<li>ProfileController</li>
<li>NotificationController</li>
<li>QRCodeController</li>
<li>PosterController</li>
</ul>
<p><strong>Database Classes (6 + 6 Connectors = 12):</strong></p>
<ul>
<li>EventDB + EventDBConnector</li>
<li>WaitingListDB + WaitingListDBConnector</li>
<li>SelectionDB + SelectionDBConnector</li>
<li>ProfileDB + ProfileDBConnector</li>
<li>PosterDB + PosterDBConnector</li>
<li>NotificationDB + NotificationDBConnector</li>
</ul>
<p><strong>Utility Classes (2):</strong></p>
<ul>
<li>DeviceIdProvider</li>
<li>PermissionManager</li>
</ul>
<hr>
<h2>Architecture Pattern: MVC (Model-View-Controller)</h2>
<p><strong>Models:</strong> Event, Profile (data structures)</p>
<p><strong>Views:</strong> Activities (user interface)</p>
<p><strong>Controllers:</strong> Business logic between Views and Models, interact with Database layer</p>
<p><strong>Database Layer:</strong> Separate layer for Firebase operations</p>
<hr>
<h2>Key Design Decisions</h2>
<ol>
<li><strong>Separation of Concerns:</strong> Activities handle UI, Controllers handle logic, DB classes handle data</li>
<li><strong>Single Responsibility:</strong> Each class has one clear purpose</li>
<li><strong>Device-Based Auth:</strong> No login system, using DeviceIdProvider for identification</li>
<li><strong>Firebase Integration:</strong> All data stored in Firestore, images in Storage</li>
<li><strong>MVC Pattern:</strong> Clear separation between presentation, business logic, and data layers</li>
</ol>
<hr>
<p><em>This represents the core system needed for the halfway checkpoint. Additional classes (Admin, Analytics, Search, etc.) can be added in later phases.</em></p></body></html>