# Troubleshooting Guide & Common Gotchas

## Before You Start - Common Gotchas

### 🚨 Repository Privacy
**Issue**: Forgetting to make your forked repository private
**Impact**: Your game code becomes publicly visible
**Solution**: Always disconnect from fork network and set to private immediately after forking

### 🚨 Docker Desktop Not Running
**Issue**: Docker commands fail with "cannot connect to Docker daemon"
**Impact**: Can't build or test your game
**Solution**: Ensure Docker Desktop is running before executing commands

### 🚨 Plugin Dependencies
**Issue**: Missing required dependencies (LuckPerms, PlaceholderAPI)
**Impact**: Game crashes on startup
**Solution**: These are pre-installed on the platform - don't include them in your plugin folder

## Build & Deployment Issues

### Docker Build Failures

#### Out of Memory
```
Error: The build failed because the process exited too early
```
**Solution**: Increase Docker Desktop memory limit to at least 4GB

#### Permission Denied
```
Error: permission denied while trying to connect to the Docker daemon
```
**Solution**: 
- Windows: Run as administrator
- Mac/Linux: Add user to docker group: `sudo usermod -aG docker $USER`

#### Build Cache Issues
```
Error: Some layers already exist
```
**Solution**: Clear cache and rebuild
```bash
docker system prune -a
docker build --no-cache -t your-game ./server
```

### Large Image Sizes

**Problem**: Docker image exceeds 1GB
**Common Causes**:
- Including unnecessary files
- Multiple versions of same plugin
- Development/debug files included

**Solution**:
1. Check image contents: `docker run --rm -it your-game ls -la /app/plugins`
2. Remove unnecessary files
3. Use .dockerignore file

## Runtime Issues

### Server Won't Start

#### Port Already in Use
```
Error: Address already in use
```
**Solution**: Kill the process using the port
```bash
# Find process
lsof -i :25565
# Kill it
kill -9 <PID>
```

#### Java Version Mismatch
```
Error: Unsupported class file major version 60
```
**Solution**: Ensure you're compiling with Java 16 (not 17+)

### Plugin Conflicts

#### API Version Conflicts
**Symptoms**: NoSuchMethodError, ClassNotFoundException
**Common Cause**: Using different Purpur API version than platform
**Solution**: Use exactly Purpur 1.17.1 in your pom.xml

#### Duplicate Event Handlers
**Symptoms**: Events firing multiple times
**Common Cause**: Multiple plugins handling same events
**Solution**: Use event priority appropriately

## Performance Issues

### High Memory Usage

**Symptoms**: Server using more memory than allocated
**Common Causes**:
- Memory leaks in your code
- Too many entities spawned
- Large data structures not cleared

**Debugging Steps**:
1. Add to your local test: `-XX:+HeapDumpOnOutOfMemoryError`
2. Analyze with VisualVM or similar
3. Look for growing collections

### TPS Drops

**Common Causes**:
1. Synchronous database calls
2. Heavy calculations on main thread
3. Excessive entity spawning
4. Chunk loading/unloading

**Solutions**:
- Use async tasks for I/O operations
- Cache frequently accessed data
- Limit entity counts per chunk
- Pre-generate worlds when possible

## Network & API Issues

### Cannot Connect to Platform APIs

**Error**: Connection refused to network-api
**Cause**: APIs not available in local testing
**Solution**: Mock API responses for local development

### Authentication Failures

**Error**: 401 Unauthorized from platform APIs
**Cause**: Missing or invalid JWT token
**Solution**: Token is automatically injected on platform - mock it locally

## Common Development Mistakes

### 1. Hardcoding Values
```java
// BAD
String serverIP = "192.168.1.100";

// GOOD
String serverIP = getConfig().getString("server-ip");
```

### 2. Not Handling Disconnections
```java
// BAD
Player player = Bukkit.getPlayer(uuid);
player.sendMessage("Hello"); // NPE if player left

// GOOD
Player player = Bukkit.getPlayer(uuid);
if (player != null && player.isOnline()) {
    player.sendMessage("Hello");
}
```

### 3. Blocking Main Thread
```java
// BAD
public void onCommand(CommandSender sender) {
    String data = fetchFromDatabase(); // Blocks server
}

// GOOD
public void onCommand(CommandSender sender) {
    Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
        String data = fetchFromDatabase();
        Bukkit.getScheduler().runTask(plugin, () -> {
            sender.sendMessage(data);
        });
    });
}
```

### 4. Resource Leaks
```java
// BAD
public void saveData() {
    new BukkitRunnable() {
        public void run() {
            // Task that never cancels
        }
    }.runTaskTimer(plugin, 0, 20);
}

// GOOD
private BukkitTask saveTask;

public void saveData() {
    if (saveTask != null) saveTask.cancel();
    saveTask = new BukkitRunnable() {
        public void run() {
            // Task logic
        }
    }.runTaskTimer(plugin, 0, 20);
}
```

## Platform-Specific Gotchas

### File System
- Don't write to plugin folder - use data folder
- Platform uses read-only file system for plugins
- Use provided database for persistence

### Networking
- External API calls must use HTTPS
- Implement timeouts for all HTTP requests
- Rate limit external API usage

### Security
- Never log sensitive information
- Don't trust client-side data
- Validate all player inputs

## Debug Commands

### Useful Commands for Testing
```bash
# Check server TPS
/tps

# Memory usage
/memory

# Plugin timings
/timings on
/timings report

# Entity counts
/minecraft:kill @e[type=!player]
```

## Getting Help

### Before Asking for Help
1. Check this troubleshooting guide
2. Search Discord for similar issues
3. Try with minimal plugin set
4. Collect relevant logs

### When Asking for Help Include
- Full error stacktrace
- Steps to reproduce
- Docker build command used
- Plugin list and versions
- Relevant configuration

### Help Channels
- **Discord #dev-support**: General development help
- **Discord #platform-bugs**: Platform-specific issues
- **GitHub Issues**: Bug reports and feature requests

---

**Still stuck?** Don't hesitate to ask in our [Discord](https://discord.skywalx.com) - we're here to help!