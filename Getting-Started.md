# Getting Started with Skywalx Platform

> **Note**: This is an evolving document. We're actively working on simplifying this process even further. Check back regularly for updates!

Welcome! Getting your game onto Skywalx is straightforward. Here's how:

## Step 1: Fork Our Template

1. Go to [platform-product-base](https://github.com/Skywalx/platform-product-base)
2. Click "Fork" to create your own copy
3. Name it `product-your-game-name` (e.g., `product-awesome-pvp`)

## Step 2: Make Your Repository Private

Since GitHub forks start public, you need to:
1. Go to Settings → Danger Zone
2. Click "Change repository visibility" → "Change to private"
3. Confirm the change

## Step 3: Grant Access to Skywalx

Add our deployment bot to your repository:
1. Go to Settings → Manage access
2. Click "Add people"
3. Add `SkywalxPlatform` as a collaborator
4. This allows us to build and deploy your game automatically

## Step 4: Add Your Game Files

1. Clone your private repository
2. Navigate to the `server` folder
3. Add your plugin JARs to `server/plugins/`
4. Add your configuration files
5. Modify `server.properties` if needed
6. Commit and push your changes

## Step 5: Test Locally (Optional but Recommended)

Before submitting for deployment, ensure your game runs properly:
```bash
# Details on local testing coming soon
# For now, ensure your plugin works on Purpur 1.17.1
```

## Step 6: Request Deployment

1. Join our [Discord](https://discord.skywalx.com/)
2. Contact any Skywalx developer directly
3. Provide:
   - Your repository URL
   - Game name and description
   - Any special requirements

## What Happens Next?

Once you've granted access and submitted your request:
1. We fork your repository to our organization
2. Our automated pipeline builds your game
3. We deploy it to the platform
4. You receive confirmation when it's live (usually within 24-48 hours)

## Important Notes

- **Version**: We use Purpur 1.17.1
- **Dependencies**: LuckPerms and PlaceholderAPI are pre-installed
- **Testing**: Always test your plugin locally first
- **Updates**: Just push changes to your repo and request a redeploy

## Need Help?

- Check our [Troubleshooting Guide](Troubleshooting-Guide)
- Contact a Skywalx developer in Discord
- Review working examples shared by other developers

---

Ready to get started? [Fork the template](https://github.com/Skywalx/platform-product-base) now!