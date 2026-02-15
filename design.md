# Design Document: RewardPilot

## Overview

RewardPilot is a serverless, AI-powered financial strategist application built on AWS infrastructure. The system leverages Amazon Bedrock for conversational AI, Bhashini APIs for multilingual support, and a RAG (Retrieval-Augmented Generation) architecture for policy document analysis.

The architecture follows a three-tier model:
1. **Presentation Layer**: React Native mobile application with voice and chat interfaces
2. **API Layer**: Amazon API Gateway with REST endpoints
3. **Business Logic Layer**: AWS Lambda functions orchestrating AI services, data storage, and external integrations

Key design principles:
- Serverless-first for automatic scaling and cost optimization
- Event-driven architecture for asynchronous processing
- Security by design with encryption at rest and in transit
- Multilingual support as a core capability, not an afterthought

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Mobile[React Native Mobile App]
    end
    
    subgraph "API Layer"
        Gateway[Amazon API Gateway]
    end
    
    subgraph "Compute Layer"
        ChatLambda[Chat Handler Lambda]
        TripLambda[Trip Optimizer Lambda]
        PolicyLambda[Policy Watchdog Lambda]
        RecoLambda[Recommendation Lambda]
        AlertLambda[Expiry Alert Lambda]
    end
    
    subgraph "AI Services"
        Bedrock[Amazon Bedrock - Claude 3.5]
        BedrockKB[Bedrock Knowledge Base]
        Bhashini[Bhashini API]
    end
    
    subgraph "Data Layer"
        DynamoDB[(DynamoDB)]
        S3[(S3 - Policy PDFs)]
        OpenSearch[(OpenSearch Serverless)]
    end
    
    Mobile -->|HTTPS| Gateway
    Gateway --> ChatLambda
    Gateway --> TripLambda
    Gateway --> RecoLambda
    
    ChatLambda --> Bedrock
    ChatLambda --> Bhashini
    ChatLambda --> BedrockKB
    ChatLambda --> DynamoDB
    
    TripLambda --> Bedrock
    TripLambda --> DynamoDB
    
    RecoLambda --> DynamoDB
    RecoLambda --> BedrockKB
    
    PolicyLambda --> S3
    PolicyLambda --> OpenSearch
    PolicyLambda --> BedrockKB
    PolicyLambda --> DynamoDB
    
    AlertLambda --> DynamoDB
    AlertLambda --> Mobile
    
    BedrockKB --> OpenSearch
    S3 --> PolicyLambda
```

### Component Interaction Flow

**Voice Query Flow:**
1. User speaks in regional language → Mobile app captures audio
2. Mobile app sends audio to Chat Handler Lambda via API Gateway
3. Chat Handler invokes Bhashini API for speech-to-text and translation
4. Translated text sent to Bedrock with conversation context
5. Bedrock generates response, queries Knowledge Base if needed
6. Response translated back to user's language via Bhashini
7. Text-to-speech conversion and delivery to mobile app

**Trip Optimization Flow:**
1. User provides trip details (expenses, dates, categories)
2. Trip Optimizer Lambda retrieves user's cards from DynamoDB
3. For each expense, calculate points/value for each card
4. Use optimization algorithm to maximize total redemption value
5. Generate payment itinerary with card assignments
6. Return timeline view to mobile app

**Policy Monitoring Flow:**
1. S3 event triggers Policy Watchdog Lambda when new PDF uploaded
2. Lambda extracts text from PDF using Amazon Textract
3. Generate embeddings and store in OpenSearch via Bedrock KB
4. Compare with previous version to detect changes
5. If devaluation detected, create alert in DynamoDB
6. Expiry Alert Lambda picks up alert and notifies user

## Components and Interfaces

### 1. Mobile Application (React Native)

**Responsibilities:**
- Render three main screens: Chat Interface, Trip Timeline, Wallet Dashboard
- Capture voice input and handle microphone permissions
- Manage user authentication state
- Request and handle location permissions
- Cache data for offline viewing

**Key Interfaces:**
```typescript
interface ChatMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: number;
  language: string;
}

interface Card {
  id: string;
  issuer: string;
  cardType: string;
  pointsBalance: number;
  redemptionValue: number;
  expiryDate?: string;
  categoryBonuses: CategoryBonus[];
}

interface CategoryBonus {
  category: string;
  pointsMultiplier: number;
}

interface TripExpense {
  id: string;
  description: string;
  amount: number;
  category: string;
  date: string;
  recommendedCardId: string;
  expectedPoints: number;
}

interface PaymentItinerary {
  tripId: string;
  expenses: TripExpense[];
  totalSavings: number;
  totalPoints: number;
}
```

### 2. API Gateway

**Responsibilities:**
- Route requests to appropriate Lambda functions
- Validate authentication tokens (JWT)
- Implement rate limiting and throttling
- Transform request/response formats
- Enable CORS for mobile app

**Endpoints:**
```
POST /api/v1/chat
  - Body: { message: string, language: string, sessionId: string }
  - Response: { response: string, language: string }

POST /api/v1/chat/voice
  - Body: { audioData: base64, language: string, sessionId: string }
  - Response: { response: string, audioData: base64, language: string }

POST /api/v1/trip/optimize
  - Body: { expenses: TripExpense[], userId: string }
  - Response: PaymentItinerary

GET /api/v1/recommendation
  - Query: { latitude: number, longitude: number, userId: string }
  - Response: { recommendedCard: Card, reason: string, expectedPoints: number }

GET /api/v1/cards
  - Query: { userId: string }
  - Response: { cards: Card[] }

POST /api/v1/cards
  - Body: { userId: string, card: Card }
  - Response: { cardId: string }

DELETE /api/v1/cards/{cardId}
  - Response: { success: boolean }

GET /api/v1/alerts
  - Query: { userId: string }
  - Response: { alerts: Alert[] }
```

### 3. Chat Handler Lambda

**Responsibilities:**
- Process text and voice chat messages
- Integrate with Bhashini API for translation
- Maintain conversation context
- Query Bedrock Knowledge Base for card information
- Generate responses using Claude 3.5 Sonnet

**Implementation:**
```python
def lambda_handler(event, context):
    """
    Handle chat requests with optional voice input
    """
    body = json.loads(event['body'])
    user_message = body.get('message')
    audio_data = body.get('audioData')
    language = body.get('language', 'en')
    session_id = body.get('sessionId')
    
    # If audio provided, convert to text
    if audio_data:
        user_message = bhashini_speech_to_text(audio_data, language)
    
    # Translate to English if needed
    if language != 'en':
        user_message_en = bhashini_translate(user_message, language, 'en')
    else:
        user_message_en = user_message
    
    # Retrieve conversation history
    conversation_history = get_conversation_history(session_id)
    
    # Query knowledge base if needed
    context = query_knowledge_base(user_message_en)
    
    # Generate response with Bedrock
    response_en = generate_bedrock_response(
        user_message_en, 
        conversation_history, 
        context
    )
    
    # Translate response back
    if language != 'en':
        response = bhashini_translate(response_en, 'en', language)
    else:
        response = response_en
    
    # Save to conversation history
    save_conversation_turn(session_id, user_message, response)
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'response': response,
            'language': language
        })
    }
```

### 4. Trip Optimizer Lambda

**Responsibilities:**
- Calculate optimal card usage for trip expenses
- Maximize total redemption value across all cards
- Consider category bonuses and expiry dates
- Generate payment itinerary

**Algorithm:**
```python
def optimize_trip(expenses: List[TripExpense], cards: List[Card]) -> PaymentItinerary:
    """
    Optimize card usage for a trip to maximize total value
    
    Algorithm:
    1. For each expense, calculate points earned with each card
    2. Consider category bonuses for the expense category
    3. Calculate redemption value for points earned
    4. Use greedy algorithm: assign card with highest value per expense
    5. Tie-breaker: prefer card with points expiring soonest
    """
    itinerary = []
    
    for expense in expenses:
        best_card = None
        best_value = 0
        
        for card in cards:
            # Calculate points for this expense with this card
            base_points = expense.amount * card.base_points_rate
            
            # Apply category bonus if applicable
            bonus = get_category_bonus(card, expense.category)
            total_points = base_points * bonus
            
            # Calculate redemption value
            redemption_value = total_points * card.points_to_rupee_rate
            
            # Tie-breaker: prefer cards with expiring points
            if redemption_value > best_value:
                best_value = redemption_value
                best_card = card
            elif redemption_value == best_value and card.expiry_date:
                if not best_card.expiry_date or card.expiry_date < best_card.expiry_date:
                    best_card = card
        
        itinerary.append({
            'expense': expense,
            'card': best_card,
            'points_earned': calculate_points(expense, best_card),
            'value': best_value
        })
    
    return PaymentItinerary(
        expenses=itinerary,
        total_savings=sum(item['value'] for item in itinerary)
    )
```

### 5. Recommendation Lambda

**Responsibilities:**
- Provide just-in-time card recommendations
- Use geolocation to identify merchant category
- Consider current points balances and expiry dates
- Return best card with reasoning

**Implementation:**
```python
def get_recommendation(latitude: float, longitude: float, user_id: str) -> dict:
    """
    Recommend best card for current location
    """
    # Identify nearby merchants using geolocation
    merchants = identify_nearby_merchants(latitude, longitude)
    
    if not merchants:
        return {'error': 'No merchants identified at this location'}
    
    # Get primary merchant category
    category = merchants[0]['category']
    
    # Retrieve user's cards
    cards = get_user_cards(user_id)
    
    # Calculate value for each card
    recommendations = []
    for card in cards:
        bonus = get_category_bonus(card, category)
        base_value = card.base_points_rate * card.points_to_rupee_rate
        total_value = base_value * bonus
        
        # Boost score if points expiring soon
        expiry_boost = 0
        if card.expiry_date:
            days_to_expiry = (card.expiry_date - datetime.now()).days
            if days_to_expiry < 30:
                expiry_boost = 0.1
        
        recommendations.append({
            'card': card,
            'value': total_value + expiry_boost,
            'reason': f"{bonus}x points for {category}"
        })
    
    # Sort by value and return best
    best = max(recommendations, key=lambda x: x['value'])
    
    return {
        'recommendedCard': best['card'],
        'reason': best['reason'],
        'expectedPoints': calculate_expected_points(best['card'], category)
    }
```

### 6. Policy Watchdog Lambda

**Responsibilities:**
- Monitor S3 for new policy documents
- Extract text from PDFs using Amazon Textract
- Generate embeddings and update Knowledge Base
- Detect devaluations by comparing versions
- Create alerts for users

**Implementation:**
```python
def lambda_handler(event, context):
    """
    Triggered by S3 event when new policy PDF uploaded
    """
    # Extract S3 object details
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']
    
    # Extract card issuer and type from key
    # Format: policies/{issuer}/{card_type}/policy_v{version}.pdf
    issuer, card_type, version = parse_s3_key(key)
    
    # Extract text from PDF
    pdf_text = extract_text_from_pdf(bucket, key)
    
    # Parse key terms
    terms = parse_policy_terms(pdf_text)
    
    # Generate embeddings and store in OpenSearch
    embeddings = generate_embeddings(pdf_text)
    store_in_opensearch(embeddings, issuer, card_type, version)
    
    # Compare with previous version
    previous_version = get_previous_version(issuer, card_type)
    if previous_version:
        changes = detect_changes(terms, previous_version['terms'])
        devaluations = identify_devaluations(changes)
        
        if devaluations:
            # Create alerts for affected users
            affected_users = get_users_with_card(issuer, card_type)
            for user_id in affected_users:
                create_alert(user_id, {
                    'type': 'devaluation',
                    'issuer': issuer,
                    'card_type': card_type,
                    'changes': devaluations,
                    'timestamp': datetime.now().isoformat()
                })
    
    # Update knowledge base metadata
    update_knowledge_base_metadata(issuer, card_type, version, terms)
    
    return {'statusCode': 200, 'body': 'Policy processed successfully'}

def identify_devaluations(changes: List[dict]) -> List[dict]:
    """
    Identify changes that represent devaluations
    """
    devaluations = []
    
    for change in changes:
        if change['field'] == 'points_rate' and change['new_value'] < change['old_value']:
            devaluations.append({
                'type': 'points_rate_reduction',
                'description': f"Points earning rate reduced from {change['old_value']} to {change['new_value']}",
                'impact': 'negative'
            })
        elif change['field'] == 'redemption_value' and change['new_value'] < change['old_value']:
            devaluations.append({
                'type': 'redemption_devaluation',
                'description': f"Redemption value reduced from {change['old_value']} to {change['new_value']}",
                'impact': 'negative'
            })
        elif change['field'] == 'expiry_period' and change['new_value'] < change['old_value']:
            devaluations.append({
                'type': 'expiry_reduction',
                'description': f"Points expiry period reduced from {change['old_value']} to {change['new_value']} months",
                'impact': 'negative'
            })
    
    return devaluations
```

### 7. Expiry Alert Lambda

**Responsibilities:**
- Run daily to check for expiring points
- Generate alerts for points expiring within 30 days
- Suggest redemption options
- Send notifications to users

**Implementation:**
```python
def lambda_handler(event, context):
    """
    Scheduled daily via EventBridge
    """
    today = datetime.now()
    threshold_date = today + timedelta(days=30)
    
    # Query all cards with expiry dates
    cards_with_expiry = query_cards_with_expiry()
    
    for card in cards_with_expiry:
        if card['expiry_date'] <= threshold_date:
            days_remaining = (card['expiry_date'] - today).days
            
            # Get redemption options
            redemption_options = get_redemption_options(card)
            
            # Create alert
            alert = {
                'user_id': card['user_id'],
                'type': 'expiry_warning',
                'card_id': card['id'],
                'points': card['points_balance'],
                'expiry_date': card['expiry_date'].isoformat(),
                'days_remaining': days_remaining,
                'redemption_value': card['redemption_value'],
                'redemption_options': redemption_options[:3],  # Top 3
                'timestamp': today.isoformat()
            }
            
            save_alert(alert)
            
            # Send push notification
            send_push_notification(
                card['user_id'],
                f"{card['points_balance']} points expiring in {days_remaining} days",
                f"Redeem now to save ₹{card['redemption_value']}"
            )
    
    return {'statusCode': 200, 'body': f'Processed {len(cards_with_expiry)} cards'}
```

## Data Models

### DynamoDB Tables

**Users Table:**
```
PK: USER#{user_id}
SK: PROFILE
Attributes:
  - user_id: string
  - email: string
  - phone: string
  - preferred_language: string
  - created_at: timestamp
  - last_login: timestamp
```

**Cards Table:**
```
PK: USER#{user_id}
SK: CARD#{card_id}
Attributes:
  - card_id: string
  - user_id: string
  - issuer: string
  - card_type: string
  - points_balance: number
  - base_points_rate: number
  - points_to_rupee_rate: number
  - expiry_date: timestamp (optional)
  - category_bonuses: map
  - last_updated: timestamp
```

**Conversations Table:**
```
PK: SESSION#{session_id}
SK: MESSAGE#{timestamp}
Attributes:
  - session_id: string
  - user_id: string
  - role: string (user|assistant)
  - content: string
  - language: string
  - timestamp: number
```

**Alerts Table:**
```
PK: USER#{user_id}
SK: ALERT#{alert_id}
Attributes:
  - alert_id: string
  - user_id: string
  - type: string (expiry_warning|devaluation)
  - card_id: string (optional)
  - content: map
  - read: boolean
  - created_at: timestamp
```

**Trips Table:**
```
PK: USER#{user_id}
SK: TRIP#{trip_id}
Attributes:
  - trip_id: string
  - user_id: string
  - name: string
  - expenses: list
  - payment_itinerary: map
  - total_savings: number
  - created_at: timestamp
```

### OpenSearch Index Schema

**Policy Documents Index:**
```json
{
  "mappings": {
    "properties": {
      "document_id": { "type": "keyword" },
      "issuer": { "type": "keyword" },
      "card_type": { "type": "keyword" },
      "version": { "type": "keyword" },
      "content": { "type": "text" },
      "embedding": { "type": "knn_vector", "dimension": 1536 },
      "terms": {
        "type": "nested",
        "properties": {
          "points_rate": { "type": "float" },
          "redemption_value": { "type": "float" },
          "expiry_period_months": { "type": "integer" },
          "category_bonuses": { "type": "object" }
        }
      },
      "upload_date": { "type": "date" }
    }
  }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Language Round-Trip Preservation

*For any* voice query in a supported regional language, processing the query and generating a response should result in a response in the same language as the input query.

**Validates: Requirements 1.1, 1.3**

### Property 2: Translation to English for Processing

*For any* voice query in a non-English supported language, the system should translate it to English before processing with the AI model.

**Validates: Requirements 1.2**

### Property 3: Voice Input Error Handling

*For any* invalid or unclear audio input, the system should return an error response prompting retry or text input alternative, rather than processing invalid data.

**Validates: Requirements 1.4**

### Property 4: Trip Itinerary Generation

*For any* trip with a list of expenses and a set of connected cards, the system should generate a payment itinerary that assigns exactly one card to each expense.

**Validates: Requirements 2.1**

### Property 5: Optimal Card Selection

*For any* trip itinerary generated by the optimizer, the total redemption value should be greater than or equal to the redemption value obtained by using any single card for all expenses.

**Validates: Requirements 2.2**

### Property 6: Itinerary Completeness

*For any* generated payment itinerary, each expense entry should contain the expense details, recommended card ID, and expected points to be earned.

**Validates: Requirements 2.3**

### Property 7: Chronological Expense Ordering

*For any* trip timeline display, expenses should be ordered by date in ascending chronological order.

**Validates: Requirements 2.4**

### Property 8: Savings Calculation Accuracy

*For any* payment itinerary, the displayed total savings should equal the difference between the optimized itinerary value and the best single-card value.

**Validates: Requirements 2.5**

### Property 9: Geolocation-Based Merchant Identification

*For any* valid geolocation coordinates, the recommendation system should attempt to identify nearby merchants or return an indication that no merchants were found.

**Validates: Requirements 3.1**

### Property 10: Maximum Value Card Recommendation

*For any* merchant category and set of user cards, the recommended card should have a redemption value greater than or equal to all other cards for that category.

**Validates: Requirements 3.2**

### Property 11: Expiry-Based Tie Breaking

*For any* two cards with equal redemption value for a merchant category, if one has an earlier expiry date, that card should be recommended.

**Validates: Requirements 3.3**

### Property 12: Recommendation Output Completeness

*For any* card recommendation, the response should include the recommended card details and the expected points to be earned.

**Validates: Requirements 3.4**

### Property 13: Geolocation Fallback

*For any* recommendation request without valid geolocation data, the system should provide an alternative method for merchant category selection.

**Validates: Requirements 3.5**

### Property 14: Expiry Alert Generation

*For any* card with points having an expiry date within 30 days, the system should generate an alert for the card owner.

**Validates: Requirements 4.1**

### Property 15: Expiry Alert Completeness

*For any* expiry alert, it should contain the points amount, expiry date, and redemption value.

**Validates: Requirements 4.2**

### Property 16: Redemption Options Ranking

*For any* expiry alert with redemption options, there should be at least three options, and they should be ordered by redemption value in descending order.

**Validates: Requirements 4.3**

### Property 17: Expiry Warning Indicator

*For any* card displayed on the wallet dashboard with expiry within 30 days, a warning indicator should be present in the rendered output.

**Validates: Requirements 4.4**

### Property 18: Redemption Instructions Inclusion

*For any* expiry alert, it should contain redemption links or instructions.

**Validates: Requirements 4.5**

### Property 19: Policy Document Processing Trigger

*For any* new policy document uploaded to S3, the system should trigger processing within a reasonable time window (e.g., 5 minutes).

**Validates: Requirements 5.1**

### Property 20: Policy Term Extraction

*For any* processed policy document, the extracted data should include points earning rates, redemption values, and expiry rules.

**Validates: Requirements 5.2**

### Property 21: Devaluation Detection

*For any* two versions of a policy document where the new version has lower points rates, lower redemption values, or shorter expiry periods, the system should identify these as devaluations.

**Validates: Requirements 5.3**

### Property 22: Devaluation Notification Content

*For any* detected devaluation, the notification should include a summary of what changed and the impact on the user.

**Validates: Requirements 5.4**

### Property 23: Policy Version Comparison

*For any* new policy document version, the system should compare it against the previous version and identify all differences.

**Validates: Requirements 5.5**

### Property 24: Card Data Round-Trip

*For any* card added by a user, retrieving the card should return all the originally provided details including issuer, type, and points balance.

**Validates: Requirements 6.1, 6.5**

### Property 25: Sensitive Data Encryption

*For any* card or user data stored in the database, sensitive fields should be encrypted and not stored in plaintext.

**Validates: Requirements 6.2, 10.2**

### Property 26: Wallet Dashboard Completeness

*For any* user's wallet dashboard, all connected cards should be displayed with their current points and redemption value.

**Validates: Requirements 6.3**

### Property 27: Card Deletion Completeness

*For any* card removed by a user, subsequent queries for that card should return no results, confirming complete deletion.

**Validates: Requirements 6.4**

### Property 28: Conversation Context Preservation

*For any* conversation session with multiple messages, responses should reference or acknowledge information from previous messages in the same session.

**Validates: Requirements 7.2**

### Property 29: Knowledge Base Query for Card Benefits

*For any* user query about card benefits or features, the system should query the knowledge base and include retrieved information in the response.

**Validates: Requirements 7.3**

### Property 30: Message History Display

*For any* active chat session, all messages exchanged in that session should be displayed in the chat interface.

**Validates: Requirements 7.4**

### Property 31: Limitation Acknowledgment

*For any* query that the system cannot answer, the response should explicitly state the limitation and suggest alternatives.

**Validates: Requirements 7.5**

### Property 32: Total Redemption Value Aggregation

*For any* wallet dashboard, the total redemption value should equal the sum of redemption values across all connected cards.

**Validates: Requirements 8.1**

### Property 33: Maximum Redemption Value Selection

*For any* card's redemption value calculation, the value should be based on the highest-value redemption option available for that card.

**Validates: Requirements 8.2**

### Property 34: Currency Format Consistency

*For any* redemption value displayed on the wallet dashboard, it should be formatted in Indian Rupees (INR).

**Validates: Requirements 8.3**

### Property 35: Reactive Value Recalculation

*For any* change to a card's points balance, the total redemption value should be recalculated and updated.

**Validates: Requirements 8.4**

### Property 36: Per-Card Value Breakdown

*For any* wallet dashboard, each card's individual redemption value should be displayed separately.

**Validates: Requirements 8.5**

### Property 37: Merchant Category Classification

*For any* identified merchant, it should be assigned to exactly one category from the supported category list.

**Validates: Requirements 9.1**

### Property 38: Category Bonus Consideration

*For any* card recommendation, if a card has a category bonus for the merchant's category, the recommendation should reflect the bonus in the expected points calculation.

**Validates: Requirements 9.2**

### Property 39: Category Bonus Storage

*For any* card stored in the knowledge base, category bonus information should be included in the stored data.

**Validates: Requirements 9.3**

### Property 40: Base Rate Fallback

*For any* recommendation where merchant category is unknown or unavailable, the system should use the card's base points earning rate.

**Validates: Requirements 9.4**

### Property 41: Unauthenticated Request Rejection

*For any* API request without a valid authentication token, the system should reject the request with an authentication error.

**Validates: Requirements 10.1, 12.2**

### Property 42: Session Timeout Enforcement

*For any* user session, if there is no activity for 30 minutes, the session should be invalidated and require re-authentication.

**Validates: Requirements 10.4**

### Property 43: Session Cleanup on Logout

*For any* user logout action, all session data should be cleared from the client device.

**Validates: Requirements 10.5**

### Property 44: Offline Data Access

*For any* mobile app with cached data, when network connectivity is lost, the app should display cached data and queue write operations for later synchronization.

**Validates: Requirements 11.4**

### Property 45: Standardized Error Responses

*For any* API error, the response should include a standard error format with an appropriate HTTP status code (4xx for client errors, 5xx for server errors).

**Validates: Requirements 12.3**

### Property 46: Rate Limiting Enforcement

*For any* API endpoint, when request rate exceeds the configured limit, subsequent requests should be throttled with a 429 status code.

**Validates: Requirements 12.4**

### Property 47: Request Logging

*For any* API request received, a log entry should be created with request details for monitoring and debugging.

**Validates: Requirements 12.5**

### Property 48: Lambda Execution Time Limit

*For any* Lambda function invocation, processing should complete within 30 seconds or return a timeout error.

**Validates: Requirements 13.3**

### Property 49: Lambda Retry with Backoff

*For any* Lambda function failure, the system should retry the operation with exponentially increasing delays between attempts.

**Validates: Requirements 13.5**

### Property 50: S3 Upload Processing Trigger

*For any* policy document uploaded to the designated S3 bucket, a processing Lambda function should be triggered automatically.

**Validates: Requirements 14.1**

### Property 51: Document Embedding Generation

*For any* processed policy document, vector embeddings should be generated and stored.

**Validates: Requirements 14.2**

### Property 52: Embedding Storage in OpenSearch

*For any* generated document embedding, it should be stored in and retrievable from Amazon OpenSearch Serverless.

**Validates: Requirements 14.3**

### Property 53: Knowledge Base Query Results

*For any* knowledge base query, the system should return at least one relevant document section if matching content exists.

**Validates: Requirements 14.4**

### Property 54: Policy Document Version History

*For any* policy document with multiple uploads, all versions should be stored and retrievable by version identifier.

**Validates: Requirements 14.5**

## Error Handling

### Error Categories

**1. User Input Errors:**
- Invalid voice input: Return error message prompting retry or text input
- Missing required fields: Return 400 Bad Request with field validation errors
- Invalid geolocation: Fall back to manual category selection
- Malformed requests: Return 400 Bad Request with descriptive error

**2. Authentication Errors:**
- Missing token: Return 401 Unauthorized
- Invalid token: Return 401 Unauthorized
- Expired session: Return 401 Unauthorized with session expired message
- Insufficient permissions: Return 403 Forbidden

**3. External Service Errors:**
- Bhashini API failure: Fall back to English-only mode, notify user
- Bedrock API failure: Return 503 Service Unavailable, implement retry with backoff
- OpenSearch unavailable: Return cached results if available, otherwise 503
- S3 access errors: Log error, retry with exponential backoff

**4. Data Errors:**
- Card not found: Return 404 Not Found
- User not found: Return 404 Not Found
- Invalid card data: Return 400 Bad Request with validation errors
- Duplicate card: Return 409 Conflict

**5. Business Logic Errors:**
- No cards connected: Return informative message prompting card addition
- Insufficient data for optimization: Return 400 with missing data details
- No redemption options available: Return message with explanation

### Error Response Format

All API errors follow this standard format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "Additional context",
      "suggestion": "How to fix the error"
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "uuid"
  }
}
```

### Retry Strategy

**Exponential Backoff Configuration:**
- Initial delay: 100ms
- Maximum delay: 30 seconds
- Maximum attempts: 3
- Backoff multiplier: 2

**Retryable Operations:**
- External API calls (Bhashini, Bedrock)
- Database operations (DynamoDB, OpenSearch)
- S3 operations
- Lambda invocations

**Non-Retryable Errors:**
- Authentication failures (401, 403)
- Validation errors (400)
- Not found errors (404)
- Rate limiting (429) - client should implement backoff

## Testing Strategy

### Dual Testing Approach

RewardPilot requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of correct behavior
- Edge cases (empty inputs, boundary values)
- Error conditions and exception handling
- Integration points between components
- Mock external service responses

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be preserved
- Round-trip properties (serialization, translation)
- Metamorphic properties (optimization guarantees)

### Property-Based Testing Configuration

**Framework:** Use `hypothesis` for Python Lambda functions

**Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with: `Feature: reward-pilot, Property {N}: {property_text}`
- Seed-based reproducibility for failed tests
- Shrinking enabled to find minimal failing examples

**Example Property Test Structure:**

```python
from hypothesis import given, strategies as st
import pytest

@given(
    expenses=st.lists(
        st.builds(
            TripExpense,
            amount=st.floats(min_value=100, max_value=100000),
            category=st.sampled_from(['dining', 'travel', 'fuel', 'groceries']),
            date=st.datetimes()
        ),
        min_size=1,
        max_size=20
    ),
    cards=st.lists(
        st.builds(
            Card,
            points_rate=st.floats(min_value=0.5, max_value=5.0),
            redemption_rate=st.floats(min_value=0.2, max_value=1.0)
        ),
        min_size=1,
        max_size=10
    )
)
@pytest.mark.property_test
def test_property_5_optimal_card_selection(expenses, cards):
    """
    Feature: reward-pilot, Property 5: Optimal Card Selection
    
    For any trip itinerary generated by the optimizer, the total redemption 
    value should be greater than or equal to the redemption value obtained 
    by using any single card for all expenses.
    """
    # Generate optimized itinerary
    optimized = optimize_trip(expenses, cards)
    optimized_value = optimized.total_savings
    
    # Calculate value for each single card
    for card in cards:
        single_card_value = sum(
            calculate_points(expense, card) * card.redemption_rate
            for expense in expenses
        )
        
        # Optimized should be >= any single card
        assert optimized_value >= single_card_value, \
            f"Optimized value {optimized_value} less than single card {card.id} value {single_card_value}"
```

### Unit Testing Strategy

**Test Organization:**
- One test file per Lambda function
- Separate test files for utility modules
- Integration tests for API Gateway endpoints
- Mock external services (Bedrock, Bhashini, OpenSearch)

**Coverage Targets:**
- Minimum 80% code coverage
- 100% coverage for critical paths (authentication, payment optimization)
- All error handling paths tested

**Example Unit Test:**

```python
def test_expiry_alert_generation_within_30_days():
    """Test that cards expiring within 30 days generate alerts"""
    # Arrange
    today = datetime.now()
    expiry_date = today + timedelta(days=15)
    card = Card(
        id='card-123',
        user_id='user-456',
        points_balance=5000,
        expiry_date=expiry_date
    )
    
    # Act
    alerts = generate_expiry_alerts([card])
    
    # Assert
    assert len(alerts) == 1
    assert alerts[0]['card_id'] == 'card-123'
    assert alerts[0]['days_remaining'] == 15
    assert 'redemption_options' in alerts[0]

def test_expiry_alert_not_generated_beyond_30_days():
    """Test that cards expiring beyond 30 days don't generate alerts"""
    # Arrange
    today = datetime.now()
    expiry_date = today + timedelta(days=45)
    card = Card(
        id='card-123',
        user_id='user-456',
        points_balance=5000,
        expiry_date=expiry_date
    )
    
    # Act
    alerts = generate_expiry_alerts([card])
    
    # Assert
    assert len(alerts) == 0
```

### Integration Testing

**API Integration Tests:**
- Test complete request/response cycles through API Gateway
- Verify authentication and authorization
- Test rate limiting behavior
- Validate error response formats

**Service Integration Tests:**
- Test Lambda → DynamoDB interactions
- Test Lambda → Bedrock interactions (with mocks)
- Test S3 → Lambda event triggers
- Test EventBridge → Lambda scheduled invocations

### Testing Infrastructure

**Local Development:**
- Use LocalStack for AWS service emulation
- Mock Bedrock and Bhashini APIs
- Use pytest for test execution
- Use coverage.py for coverage reporting

**CI/CD Pipeline:**
- Run all tests on every commit
- Generate coverage reports
- Run property tests with increased iterations (500) in CI
- Integration tests run against staging environment

**Test Data Management:**
- Use factories for test data generation
- Maintain sample policy PDFs for testing
- Use hypothesis strategies for property test data
- Sanitize production data for testing (no real user data)
