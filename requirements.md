# Requirements Document: RewardPilot

## Introduction

RewardPilot is a Generative AI financial strategist agent designed to help middle-class users in India maximize credit card rewards value. Unlike existing apps that provide retrospective analysis, RewardPilot acts as a proactive "GPS" for optimal spending strategies, offering real-time recommendations, trip optimization, and policy monitoring across multiple credit cards.

The system targets users who hold multiple credit cards and want to maximize rewards points value through intelligent spending decisions, expiry management, and awareness of policy changes.

## Glossary

- **RewardPilot**: The complete AI-powered credit card rewards optimization system
- **User**: An individual who owns one or more credit cards and uses RewardPilot
- **Card**: A credit card registered in the User's RewardPilot account
- **Points**: Reward points accumulated on a Card
- **Trip**: A planned journey or purchase sequence requiring multiple payments
- **Payment_Itinerary**: An ordered sequence of Card usage recommendations for a Trip
- **Redemption_Value**: The monetary equivalent of Points when redeemed
- **Expiry_Date**: The date when Points become invalid
- **Policy_Document**: Terms and conditions PDF from a card issuer
- **Devaluation**: A reduction in Points value or benefits in a Policy_Document
- **Voice_Query**: User input provided through speech in a regional language
- **Geolocation**: The User's current geographic coordinates
- **Merchant**: A business establishment where payments can be made
- **Bhashini_API**: Government API for Indian language translation and speech processing
- **RAG_System**: Retrieval-Augmented Generation system for document analysis
- **Knowledge_Base**: Vector database storing Policy_Documents and card information
- **Chat_Interface**: The conversational UI where Users interact with RewardPilot
- **Wallet_Dashboard**: UI screen displaying all connected Cards and their values
- **Trip_Timeline**: Visual representation of a Payment_Itinerary

## Requirements

### Requirement 1: Vernacular Voice Interface

**User Story:** As a user, I want to interact with RewardPilot using voice in my regional language, so that I can get advice without typing in English.

#### Acceptance Criteria

1. WHEN a User speaks a Voice_Query in Hindi, THE RewardPilot SHALL process the query and respond in Hindi
2. WHEN a User speaks a Voice_Query in a supported regional language, THE RewardPilot SHALL translate it to English using Bhashini_API
3. WHEN RewardPilot generates a response, THE RewardPilot SHALL translate the response back to the User's language using Bhashini_API
4. WHEN voice input is unclear or fails, THE RewardPilot SHALL prompt the User to retry or use text input
5. THE Chat_Interface SHALL display a microphone button for initiating Voice_Query input

### Requirement 2: Trip Optimization Engine

**User Story:** As a user planning a trip, I want RewardPilot to tell me which card to use for each expense, so that I minimize my total cash outflow.

#### Acceptance Criteria

1. WHEN a User provides trip details including expenses, THE RewardPilot SHALL generate a Payment_Itinerary across all connected Cards
2. WHEN generating a Payment_Itinerary, THE RewardPilot SHALL calculate the optimal Card sequence to maximize total Redemption_Value
3. WHEN displaying a Payment_Itinerary, THE RewardPilot SHALL show each expense with the recommended Card and expected Points earned
4. THE Trip_Timeline SHALL display expenses in chronological order with Card assignments
5. WHEN a Payment_Itinerary is created, THE RewardPilot SHALL calculate and display the total cash savings compared to using a single Card

### Requirement 3: Just-in-Time Recommendations

**User Story:** As a user at a merchant location, I want RewardPilot to recommend the best card to use right now, so that I maximize rewards for this purchase.

#### Acceptance Criteria

1. WHEN a User requests a recommendation, THE RewardPilot SHALL use the User's Geolocation to identify nearby Merchants
2. WHEN a Merchant is identified, THE RewardPilot SHALL analyze all connected Cards to determine which offers the highest Redemption_Value for that Merchant category
3. WHEN multiple Cards offer similar value, THE RewardPilot SHALL recommend the Card with Points closest to Expiry_Date
4. THE RewardPilot SHALL display the recommended Card with the expected Points to be earned
5. WHEN Geolocation is unavailable, THE RewardPilot SHALL allow manual Merchant category selection

### Requirement 4: Expiry Rescue Alert

**User Story:** As a user with expiring points, I want RewardPilot to warn me in advance and suggest redemption options, so that I don't lose my rewards value.

#### Acceptance Criteria

1. WHEN Points on any Card have an Expiry_Date within 30 days, THE RewardPilot SHALL send an alert to the User
2. WHEN sending an expiry alert, THE RewardPilot SHALL include the Points amount, Expiry_Date, and Redemption_Value
3. WHEN Points are expiring, THE RewardPilot SHALL suggest at least three redemption options ranked by value
4. THE Wallet_Dashboard SHALL display a warning indicator for Cards with Points expiring within 30 days
5. WHEN a User views an expiry alert, THE RewardPilot SHALL provide direct links or instructions for redemption

### Requirement 5: Policy Watchdog

**User Story:** As a user, I want RewardPilot to monitor my credit card terms and conditions for changes, so that I'm aware of devaluations that reduce my rewards value.

#### Acceptance Criteria

1. WHEN a new Policy_Document is published by a card issuer, THE RewardPilot SHALL download and process it into the Knowledge_Base
2. WHEN processing a Policy_Document, THE RAG_System SHALL extract key terms including Points earning rates, redemption values, and expiry rules
3. WHEN a Policy_Document changes result in Devaluation, THE RewardPilot SHALL identify the specific changes
4. WHEN Devaluation is detected, THE RewardPilot SHALL notify the User with a summary of what changed and the impact
5. THE RewardPilot SHALL compare new Policy_Documents against previous versions to detect silent changes

### Requirement 6: Card Connection and Management

**User Story:** As a user, I want to connect my credit cards to RewardPilot, so that the system can provide personalized recommendations.

#### Acceptance Criteria

1. WHEN a User adds a Card, THE RewardPilot SHALL store the Card details including issuer, type, and current Points balance
2. WHEN storing Card details, THE RewardPilot SHALL encrypt sensitive information before persisting to the database
3. THE Wallet_Dashboard SHALL display all connected Cards with their current Points and Redemption_Value
4. WHEN a User removes a Card, THE RewardPilot SHALL delete all associated data for that Card
5. THE RewardPilot SHALL allow Users to manually update Points balances for each Card

### Requirement 7: Conversational AI Interface

**User Story:** As a user, I want to have natural conversations with RewardPilot, so that I can ask questions and get advice in an intuitive way.

#### Acceptance Criteria

1. WHEN a User sends a message in the Chat_Interface, THE RewardPilot SHALL generate a contextually relevant response using Amazon Bedrock
2. WHEN generating responses, THE RewardPilot SHALL maintain conversation context across multiple messages
3. WHEN a User asks about card benefits, THE RewardPilot SHALL query the Knowledge_Base for accurate information
4. THE Chat_Interface SHALL display message history for the current session
5. WHEN RewardPilot cannot answer a query, THE RewardPilot SHALL clearly state the limitation and suggest alternatives

### Requirement 8: Rewards Value Calculation

**User Story:** As a user, I want to see the total value of my rewards across all cards, so that I understand my potential savings.

#### Acceptance Criteria

1. WHEN displaying the Wallet_Dashboard, THE RewardPilot SHALL calculate total Redemption_Value across all Cards
2. WHEN calculating Redemption_Value, THE RewardPilot SHALL use the highest value redemption option for each Card
3. THE Wallet_Dashboard SHALL display Redemption_Value in Indian Rupees
4. WHEN Points balances change, THE RewardPilot SHALL recalculate and update the total Redemption_Value
5. THE RewardPilot SHALL show a breakdown of Redemption_Value by Card on the Wallet_Dashboard

### Requirement 9: Merchant Category Recognition

**User Story:** As a user, I want RewardPilot to understand different types of merchants, so that it can recommend cards with category-specific bonuses.

#### Acceptance Criteria

1. WHEN a Merchant is identified, THE RewardPilot SHALL classify it into a category (dining, travel, fuel, groceries, etc.)
2. WHEN recommending a Card, THE RewardPilot SHALL consider category-specific bonus Points rates
3. THE Knowledge_Base SHALL store category bonus information for each Card
4. WHEN category information is unavailable, THE RewardPilot SHALL use base Points earning rates
5. THE RewardPilot SHALL support at least 10 common Merchant categories

### Requirement 10: User Authentication and Security

**User Story:** As a user, I want my financial data to be secure, so that my card information and rewards data are protected.

#### Acceptance Criteria

1. WHEN a User first accesses RewardPilot, THE RewardPilot SHALL require authentication
2. WHEN storing User data, THE RewardPilot SHALL encrypt all sensitive information at rest
3. WHEN transmitting data, THE RewardPilot SHALL use HTTPS encryption for all API calls
4. THE RewardPilot SHALL implement session timeout after 30 minutes of inactivity
5. WHEN a User logs out, THE RewardPilot SHALL clear all session data from the client

### Requirement 11: Mobile Application Interface

**User Story:** As a user, I want to access RewardPilot on my mobile device, so that I can get recommendations while I'm shopping or traveling.

#### Acceptance Criteria

1. THE RewardPilot SHALL provide a mobile application for iOS and Android devices
2. WHEN the mobile app launches, THE RewardPilot SHALL display the Chat_Interface as the default screen
3. THE mobile app SHALL provide navigation to Chat_Interface, Trip_Timeline, and Wallet_Dashboard screens
4. WHEN network connectivity is lost, THE mobile app SHALL display cached data and queue actions for later sync
5. THE mobile app SHALL request location permissions to enable Geolocation-based recommendations

### Requirement 12: API Integration Layer

**User Story:** As a system component, I want a well-defined API layer, so that the mobile app can communicate reliably with backend services.

#### Acceptance Criteria

1. THE RewardPilot SHALL expose REST APIs through Amazon API Gateway
2. WHEN an API request is received, THE RewardPilot SHALL validate authentication tokens before processing
3. WHEN API errors occur, THE RewardPilot SHALL return standardized error responses with appropriate HTTP status codes
4. THE RewardPilot SHALL implement rate limiting to prevent abuse
5. THE RewardPilot SHALL log all API requests for monitoring and debugging

### Requirement 13: Serverless Compute Architecture

**User Story:** As a system architect, I want the backend to scale automatically, so that the system handles varying loads efficiently without manual intervention.

#### Acceptance Criteria

1. THE RewardPilot SHALL implement all business logic using AWS Lambda functions
2. WHEN request volume increases, THE RewardPilot SHALL automatically scale Lambda function instances
3. WHEN Lambda functions are invoked, THE RewardPilot SHALL complete processing within 30 seconds
4. THE RewardPilot SHALL use separate Lambda functions for distinct operations (chat, trip optimization, policy analysis)
5. WHEN Lambda functions fail, THE RewardPilot SHALL retry with exponential backoff

### Requirement 14: Knowledge Base Management

**User Story:** As a system administrator, I want Policy_Documents to be automatically indexed, so that the RAG_System can retrieve accurate card information.

#### Acceptance Criteria

1. WHEN a Policy_Document is uploaded to S3, THE RewardPilot SHALL trigger automatic processing
2. WHEN processing Policy_Documents, THE RewardPilot SHALL extract text and generate vector embeddings
3. THE RewardPilot SHALL store vector embeddings in Amazon OpenSearch Serverless
4. WHEN querying the Knowledge_Base, THE RewardPilot SHALL retrieve the most relevant document sections
5. THE RewardPilot SHALL maintain version history for all Policy_Documents

### Requirement 15: Infrastructure as Code

**User Story:** As a developer, I want infrastructure defined as code, so that the system can be deployed consistently across environments.

#### Acceptance Criteria

1. THE RewardPilot SHALL define all AWS resources using CloudFormation templates
2. WHEN deploying to a new environment, THE RewardPilot SHALL create all required resources from CloudFormation templates
3. THE CloudFormation templates SHALL include all Lambda functions, API Gateway, DynamoDB tables, and S3 buckets
4. WHEN infrastructure changes are needed, THE RewardPilot SHALL update CloudFormation templates and apply changes
5. THE RewardPilot SHALL support deployment to development, staging, and production environments
