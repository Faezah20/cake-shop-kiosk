📖 Overview
Live Kiosk Demo: https://chilaykiosk.netlify.app/

Chilay is a fully interactive, voice-powered kiosk interface designed for a cake shop. It allows customers to browse cakes, design custom creations, and check out — all using touch or voice commands.

Built with accessibility in mind, the kiosk features a one-hand mode for wheelchair users, continuous voice recognition, and support for multiple languages.

✨ **Features**
Feature	Description
🎤 Voice Ordering	Continuous speech recognition with 20+ commands
♿ Accessibility Mode	One-hand/wheelchair friendly with floating scroll buttons
🎂 Cake Catalog	6 whole cakes + 6 slices in a 3×2 grid
🎨 Custom Cake Designer	Build your cake with tiers, shapes, flavors, frosting, toppings, message, and candles
💳 Smart Checkout	Cash (queue ticket), Card (tap animation), QR (countdown timer for screenshots)
🚚 Delivery Support	Enter delivery address and see it in the confirmation
🌐 Multi-Language	English, Español, 中文 — changes both UI and voice recognition language
👤 Member Scan	Tap to scan a member ID (demo: earns 10 points)
🛒 Persistent Cart	Saves items in your browser's localStorage
🔍 Zoom Mode	Enlarges everything for better visibility
🗣️ Voice Commands
The kiosk listens continuously when the microphone is active. Here's what you can say:

📍 **Navigation**
Command	Action
"Whole cakes" / "Whole"	Go to Whole Cakes catalog
"Slices" / "Piece"	Go to Cake Slices catalog
"Custom" / "Design" / "Create"	Open Custom Cake Designer
"Home" / "Menu" / "Start"	Return to welcome screen
"Bag" / "Basket"	Open shopping cart
"Payment"	Go to checkout, doesnt work in custom design.
"Back"	Go back to previous screen
"Goodbye" / "Quit"	Clear cart and return home
🛒 Cart Management
Command	Action
"Add  [cake name]"	Add cakes (e.g., "Add Oreo Cheesecake")
"[cake name]"	Add 1 of that cake (e.g., "Feuilleton Mousse")
"Remove [cake name]"	Remove 1 of that cake from cart
🎨 Custom Designer
Only works inside the Custom Designer screen:

**Command	Action**
"Round" / "Square" / "Heart"	Change cake shape
"Vanilla" / "Chocolate" / "Red velvet"	Change sponge flavor
"Cream" / "Rose" / "Matcha"	Change frosting color
"Strawberry" / "Sprinkles" / "No topping"	Change topping
"Message [your text]"	Set plaque message (e.g., "Message Happy Anniversary")
"Script" / "Bold"	Change plaque font style
"Add to cart" / "Review"	Add custom cake to cart and go to checkout
💳 Payment (in Checkout)
Command	Action
"Card" / "Credit"	Select Credit/Debit card
"Cash"	Select Cash payment
"QR" / "Mobile"	Select QR Code payment
"Pay now" / "Confirm payment"	Process payment with selected method

🚀** How to Use**
For Customers (Using the Kiosk)
Start — Tap "Touch to continue" on the welcome screen or voice to navigate.
Choose — Select "Whole Cakes", "Cake Slices", or "Custom Cake".
Browse — Scroll through the cake grid, tap any cake for details.
Add — Click "Add to Cart" or simply.
Customize — In the designer, choose tiers, shape, flavor, frosting, topping, message, and candles.
Checkout — Review your order, choose payment method (Card/Cash/QR), select Pick-up or Delivery, enter address if delivering.
Pay — tap the pay button.
Done — View your queue ticket (Cash), scan the QR code (QR), or tap your card (Card).
