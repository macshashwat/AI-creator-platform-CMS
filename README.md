# AI Creator Platform CMS

A next-generation content management system that empowers creators with AI writing assistance, smart analytics, seamless scheduling, and interactive community tools.

## Features

### ✨ AI Writing Assistant
- Smart suggestions for titles, content, and SEO optimization
- Real-time enhancement for blog posts, articles, and copy
- Improved readability and keyword targeting

### 👥 Community Building
- Grow your audience with followers and engagement tools
- Enable comments, reactions, and notifications to foster interaction
- Community management for creators and teams

### 📈 Analytics & Insights
- Track performance with detailed view counts and engagement metrics
- Audience growth statistics and interaction analysis
- Data visualization to inform strategy

### 📅 Content Scheduling
- Plan and schedule posts with a visual calendar
- Real-time updates and automation for publishing
- Flexible content queue management

### 🖼️ AI Image Transformations
- Automatic background removal and smart crop
- Add dynamic text overlays for visuals
- Enhanced and platform-adaptive images

### 🔍 Content Discovery
- Explore trending content in a personalized feed
- Discover new creators and featured posts
- Recommendations based on interests and engagement history

---

Build and grow your audience with the power of AI-driven content creation and community management!



### Make sure to create a `.env` file with following variables -

```
# Deployment used by `npx convex dev`
CONVEX_DEPLOYMENT=

NEXT_PUBLIC_CONVEX_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

CLERK_JWT_ISSUER_DOMAIN=

# Imagekit
NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY=
NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT=
IMAGEKIT_PRIVATE_KEY=

# Unsplash
NEXT_PUBLIC_UNSPLASH_ACCESS_KEY=

#Gemini
GEMINI_API_KEY=
```
### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/macshashwat/ai.git
    ```

2.  **Navigate to the project directory:**
    ```bash
    cd ai-creator-platform
    ```

3.  **Install the dependencies:**
    ```bash
    npm install
    ```

### Usage

1.  **Start the development server:**
    ```bash
    npm run dev
    ```

2.  **Start the convex backend server:**
    ```bash
    npx convex dev
    ```

3.  **Open your browser:**
    
    Navigate to [http://localhost:3000](http://localhost:3000) to see the application in action.

**Made with ❤️ by Shashwat Mishra**