Shopery - My React E-commerce Journey
Shopery is a modern e-commerce storefront I built from the ground up using React.js. The goal was to create a fast, responsive, and secure shopping experience while mastering advanced React patterns like the Context API and custom hooks.

_ Tech Stack I Used
I chose these tools because they get the job done efficiently:

Frontend: React.js (Hooks, Functional Components)

Routing: React Router v6

State Management: React Context API (for Auth and Global State)

API Handling: Axios (with custom Interceptors)

Icons: React Icons (Feather & FontAwesome)

Styling: Custom CSS3 (Fully Responsive)

_ Key Features
Here’s what I’ve implemented so far:

Full Auth Flow: I built a complete Login and Register system. The app remembers if you're logged in using global state.

Smart Navbar: Includes a functional search bar and a "click-outside-to-close" dropdown (handled with useRef).

Dynamic Shop: Users can browse products and search for specific items.

Axios Interceptors: I set up a central API instance to automatically attach tokens to requests and handle errors globally.

Responsive Design: It looks great on everything from a huge monitor to a small smartphone.

_ Project Structure
I kept the code organized so it's easy to scale:

src/api: My Axios configuration and interceptors.

src/components: Reusable UI pieces like the Navbar and Footer.

src/context: Where the "magic" happens for Auth and Global State.

src/pages: Individual page layouts (Home, Shop, Login, etc.).

_ How to Run It
If you want to test it out locally, follow these steps:

Clone the repo:

Bash

git clone https://github.com/your-username/shopery.git
Install dependencies:

Bash

npm install
Start the dev server:

Bash

npm start
_ What I Learned
While building Shopery, I really got my hands dirty with:

Managing complex states without needing Redux (using Context API).

Cleaning up event listeners in useEffect to prevent memory leaks.

Handling "Protected Routes" to keep unauthorized users away from sensitive pages.

_ Developed by
[Wesam Osama Ali]
Feel free to reach out if you have any questions about the code!
