# IP Geolocation Finder

A Java application that provides IP geolocation services with both GUI and console interfaces. This application can determine your current location, lookup specific IP addresses, and retrieve your public IP address using multiple geolocation APIs.

## Features

- **Dual Interface**: Choose between JavaFX GUI or console-based interface
- **Multiple Geolocation APIs**: Uses ip-api.com and ipinfo.io for reliable data
- **Robust Error Handling**: Automatic retry mechanism with fallback APIs
- **Network Connectivity Testing**: Checks internet connection before API calls
- **Comprehensive Location Data**: Displays IP, city, region, country, coordinates, ISP, and timezone information
- **IP Address Validation**: Validates IP address format before lookup

## Screenshots

### Console Interface
```
=================================
   IP Geolocation Finder
=================================

--- Main Menu ---
1. Get my current location
2. Lookup specific IP address
3. Get my public IP address
4. Exit
```

### GUI Interface
- Modern JavaFX interface with progress indicators
- Real-time status updates
- Easy-to-use buttons and text fields

## Requirements

- **Java 21** or higher
- **Maven 3.6+** for building
- **Internet connection** for API access
- **JavaFX** (included in dependencies)

## Dependencies

- **JavaFX Controls & FXML**: For GUI interface
- **Gson 2.10.1**: For JSON parsing
- **JUnit Jupiter 5.10.0**: For testing
- **Mockito 5.5.0**: For mocking in tests

## Installation

### Option 1: Clone and Build
```bash
git clone <repository-url>
cd Travel_Booking
mvn clean compile
```

### Option 2: Using IntelliJ IDEA
1. Open IntelliJ IDEA
2. File → Open → Select the project directory
3. Let IntelliJ import the Maven project
4. Build → Build Project

## Usage

### Running the Application

#### Method 1: Using Maven
```bash
# Run GUI version
mvn javafx:run

# Run console version
java -cp target/classes org.project.Main console

# Run GUI version
java -cp target/classes org.project.Main gui
```

#### Method 2: Using IntelliJ IDEA
1. Right-click on `Main.java`
2. Select "Run 'Main'"
3. Choose your preferred interface (GUI or Console)

#### Method 3: Command Line Arguments
```bash
# Direct console mode
java -cp target/classes org.project.Main console

# Direct GUI mode
java -cp target/classes org.project.Main gui
```

### Application Features

#### 1. Get Current Location
- Automatically detects your public IP address
- Retrieves detailed geolocation information
- Shows city, region, country, coordinates, ISP, and timezone

#### 2. Lookup Specific IP Address
- Enter any public IP address (e.g., 8.8.8.8)
- Validates IP address format
- Displays comprehensive location data

#### 3. Get Public IP Address
- Quickly retrieves your current public IP address
- Useful for network troubleshooting

## API Information

This application uses the following free geolocation APIs:

### Primary APIs
- **ip-api.com**: Comprehensive geolocation data
- **ipinfo.io**: Reliable IP information service
- **ipify.org**: Public IP address detection

### API Features
- **No API key required** for basic usage
- **Rate limiting**: Respects API rate limits
- **Fallback mechanism**: Automatically switches APIs if one fails
- **HTTPS support**: Secure connections when available

## Configuration

### Timeout Settings
- **Connection timeout**: 30 seconds
- **Request timeout**: 30 seconds
- **Retry attempts**: 3 times with 1-second delay

### Customization
You can modify timeout and retry settings in `LocationService.java`:
```java
private static final int MAX_RETRIES = 3;
private static final int RETRY_DELAY_MS = 1000;
```

## Troubleshooting

### Common Issues

#### HTTP Connect Timeout
**Problem**: "HTTP connect timed out" error
**Solutions**:
1. Check your internet connection
2. Verify firewall settings aren't blocking HTTP/HTTPS requests
3. Try running the application again (automatic retry will help)
4. Check if your ISP blocks certain API endpoints

#### JavaFX Module Warning
**Problem**: "Unsupported JavaFX configuration: classes were loaded from 'unnamed module'"
**Solution**: Add VM options in your IDE run configuration:
```
--add-modules javafx.controls,javafx.fxml
```

#### Maven Not Found
**Problem**: 'mvn' is not recognized
**Solutions**:
1. Use IntelliJ IDEA to run the project
2. Install Maven and add it to your PATH
3. Use the compiled classes directly with java command

### Network Issues
- **Proxy settings**: Configure your IDE/system proxy if behind corporate firewall
- **DNS issues**: Try using different DNS servers (8.8.8.8, 1.1.1.1)
- **VPN interference**: Temporarily disable VPN if experiencing issues

## Testing

### Running Tests
```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=LocationServiceTest
```

### Test Coverage
- **Unit tests** for LocationService methods
- **JSON parsing tests** for API responses
- **Error handling tests** for various failure scenarios
- **Mock tests** for API interactions

## Project Structure

```
Travel_Booking/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── org/project/
│   │           ├── Main.java              # Application launcher
│   │           ├── LocationApp.java       # JavaFX GUI application
│   │           ├── ConsoleLocationApp.java # Console application
│   │           ├── LocationService.java   # API service layer
│   │           └── LocationData.java      # Data model
│   └── test/
│       └── java/
│           └── org/project/
│               └── LocationServiceTest.java # Unit tests
├── pom.xml                                # Maven configuration
└── README.md                             # This file
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- **ip-api.com** for providing free geolocation API
- **ipinfo.io** for reliable IP information services
- **ipify.org** for public IP detection
- **JavaFX** community for GUI framework
- **Gson** team for JSON parsing library

## Support

If you encounter any issues or have questions:
1. Check the troubleshooting section above
2. Review the console output for specific error messages
3. Ensure your internet connection is stable
4. Verify that your firewall allows HTTP/HTTPS connections

---

**Note**: This application requires an active internet connection to function properly as it relies on external APIs for geolocation data.
