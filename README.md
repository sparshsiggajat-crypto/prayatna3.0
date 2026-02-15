# AI Campus Assistant

A comprehensive AI-powered campus helpdesk system designed for Indian colleges and universities. This system provides 24/7 assistance to students, parents, and staff for campus-related queries while reducing the need for physical office visits.

## 🎯 Features

### Core Capabilities
- **Admissions Support**: Process, eligibility, dates, documents
- **Fee Management**: Structure, payment methods, deadlines, scholarships
- **Academic Information**: Courses, calendar, exams, results
- **Campus Facilities**: Library, hostel, transport, labs, Wi-Fi, sports
- **Administration**: Office timings, contacts, holidays
- **Events & Notices**: College events, hackathons, workshops

### Technical Features
- Intelligent query analysis and topic classification
- Multi-language support (English + basic Hinglish)
- Urgency detection for time-sensitive queries
- Session management for conversation context
- Firebase integration for real-time data
- Responsive web interface
- RESTful API architecture

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Firebase account (optional, sample data included)

### Installation

1. **Clone and setup**
   ```bash
   git clone <repository-url>
   cd ai-campus-assistant
   npm install
   ```

2. **Environment configuration**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Start the application**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

4. **Access the application**
   - Web Interface: http://localhost:3000
   - API Health Check: http://localhost:3000/api/health

## 📁 Project Structure

```
ai-campus-assistant/
├── src/
│   ├── campusAssistant.js      # Core AI logic
│   └── database/
│       └── firebase.js         # Database management
├── public/
│   ├── index.html             # Web interface
│   ├── styles.css             # Styling
│   └── script.js              # Frontend logic
├── server.js                  # Express server
├── package.json               # Dependencies
└── README.md                  # Documentation
```

## 🔧 Configuration

### Environment Variables
```env
PORT=3000                      # Server port
NODE_ENV=development           # Environment
COLLEGE_NAME="Your College"    # College name
COLLEGE_CONTACT="+91-XXXXX"    # Contact number
COLLEGE_EMAIL="info@college"   # Email address
```

### Firebase Setup (Optional)
1. Create a Firebase project
2. Generate service account key
3. Update environment variables
4. Replace sample data with real Firebase calls

## 📊 API Documentation

### Chat Endpoint
```http
POST /api/chat
Content-Type: application/json

{
  "message": "What are the admission requirements?",
  "sessionId": "optional-session-id"
}
```

**Response:**
```json
{
  "response": "📚 **Admission Information:**\n\n• **Eligibility:** 12th pass with minimum 60% marks..."
}
```

### Health Check
```http
GET /api/health
```

**Response:**
```json
{
  "status": "OK",
  "timestamp": "2024-01-26T10:30:00.000Z"
}
```

## 🎨 Customization

### Adding New Topics
1. Update `topicKeywords` in `src/campusAssistant.js`
2. Add handler method (e.g., `handleNewTopicQuery`)
3. Update sample data in `src/database/firebase.js`

### Modifying Responses
- Edit response templates in handler methods
- Update sample data structure
- Customize formatting in `formatAssistantMessage`

### UI Customization
- Modify `public/styles.css` for styling
- Update `public/index.html` for structure
- Enhance `public/script.js` for functionality

## 🔒 Security Features

- Input validation and sanitization
- Rate limiting (configurable)
- Session management
- No personal data storage
- Safe error handling

## 📱 Responsive Design

- Mobile-first approach
- Touch-friendly interface
- Optimized for all screen sizes
- Progressive Web App ready

## 🚀 Deployment

### Local Development
```bash
npm run dev
```

### Production Deployment
```bash
# Build and start
npm start

# Using PM2
pm2 start server.js --name "campus-assistant"

# Using Docker
docker build -t campus-assistant .
docker run -p 3000:3000 campus-assistant
```

### Cloud Deployment
- **Heroku**: Ready for deployment
- **Vercel**: Frontend + Serverless functions
- **Firebase Hosting**: With Firebase integration
- **AWS/GCP**: Container or serverless deployment

## 🧪 Testing

### Manual Testing Queries
- "What are the admission requirements?"
- "Tell me about fee structure"
- "Library timings kya hai?" (Hinglish)
- "When is the next event?"
- "Office contact number?"

### API Testing
```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What are the hostel facilities?"}'
```

## 🔄 Data Management

### Sample Data Structure
```javascript
{
  admissions: {
    eligibility: "Requirements...",
    process: "Steps...",
    dates: "Timeline...",
    documents: "Required docs..."
  },
  fees: { /* fee information */ },
  academics: { /* academic info */ },
  facilities: { /* campus facilities */ }
}
```

### Real Firebase Integration
Replace sample data calls with:
```javascript
const db = admin.firestore();
const doc = await db.collection('campus').doc(topic).get();
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/new-feature`)
3. Commit changes (`git commit -am 'Add new feature'`)
4. Push to branch (`git push origin feature/new-feature`)
5. Create Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For technical support or questions:
- Create an issue on GitHub
- Contact the development team
- Check the documentation

## 🔮 Future Enhancements

- Voice input/output support
- Multi-language expansion
- Advanced analytics dashboard
- Integration with college ERP systems
- Mobile app development
- AI model fine-tuning for better responses

---

**Built with ❤️ for Indian educational institutions**
