# COIL Wallet - Smart Wallet Transformation TODO

Complete transformation plan to convert the smart-wallet into COIL wallet for anonymous, privacy-focused mobile payments using COIL tokens on Polygon blockchain.

### Blockchain & Smart Contracts
- [ ] Migrate from Sepolia to Polygon - Update network configs, RPC endpoints
- [ ] Deploy existing COIL token contract to Polygon mainnet
- [ ] set up paymaster, sponsor it and set rules for which transactions to sponsor

### Frontend Migration
- [ ] Remove NextJS framework - Clean up web-specific code
- [ ] Setup React Native project - TypeScript, navigation, dependencies

### Backend Infrastructure
- [ ] Create backend event listener - Monitor ERC20 transfer events
- [ ] Wallet bootstrap API - Distribute 101 COIL to new users

### Contract Integration
- [ ] Integrate COIL token contract address into frontend

### User Experience
- [ ] Anonymous wallet creation - Remove username requirements (use user ID instead of wallet name)
- [ ] Onboarding flow - Biometric setup walkthrough
- [ ] Welcome bonus system - Automatic 101 COIL distribution
- [ ] Main wallet UI - Balance display, navigation

### Payment System
- [ ] QR code scanner - Payment initiation
- [ ] QR code generator - Payment requests
- [ ] Send COIL flow - Amount input, confirmation with biometrics
- [ ] Receive COIL flow - Amount input, QR generation
- [ ] Local transaction history - Storage and display

### Infrastructure
- [ ] Push notifications - Transfer alerts
- [ ] Database setup - User addresses, push tokens

### Contract Integration
- [ ] Create frontend interface for coupon redemption

### Branding & Identity
- [ ] Update app branding - Replace Smart Wallet with COIL Wallet
- [ ] Update app icon and logos - COIL visual identity
- [ ] Update app store metadata - COIL descriptions and keywords

### Security & Privacy
- [ ] Remove GitHub link
- [ ] Audit and remove external tracking - Analytics, third-party services

### Development Infrastructure
- [ ] Set up React Native testing environment - Jest, Detox
- [ ] Create end-to-end test suite - Payment flows, wallet creation
- [ ] Set up mobile app store deployment - iOS App Store, Google Play
- [ ] Configure CI/CD pipeline - Automated builds and testing
- [ ] Optimize for mobile performance - Bundle size, startup time

### Enhanced Features
- [ ] GPS integration - Optional location tracking
- [ ] Custom QR products - Product management system
- [ ] Coupon analytics - Redemption tracking tools
- [ ] FAQ & onboarding video - User education
- [ ] Governance voting - COIL distribution proposals
- [ ] NFC payments - Android contactless payments
- [ ] Transaction metadata - Product names, reasons
- [ ] Wallet recovery - Phone/SMS backup
- [ ] Multi-language support - Internationalization
- [ ] Inventory tracking - Basic stock management
- [ ] Multiple account prevention - Anti-fraud measures
- [ ] Implement offline functionality - Local storage, sync when online

### Cleanup
- [ ] Remove WalletConnect - Not needed for COIL use case

---

## Project Overview

**Mission:** Create an anonymous, privacy-focused mobile payment system for protest economy using COIL tokens on Polygon blockchain with zero user fees.

**Key Features:**
- Anonymous wallet creation with abstracted private keys
- Biometric authentication for wallet unlock and transaction signing
- Zero user fees - all gas costs sponsored by the system
- QR code payments using COIL tokens only
- 101 COIL welcome bonus for new users
- Privacy-first architecture with no saved phone numbers, no KYC, no personal data

**Tech Stack:**
- Frontend: React Native (migrating from Next.js)
- Blockchain: Polygon (migrating from Sepolia)
- Token: COIL (Custom ERC20 - already deployed in ~/Developer/COIL)

**Token Allocations:**
- 300M COIL for new users' welcome bonuses
- 200M COIL for protest organizations
- 500M COIL mintable by owner (later transferred to governance)
- 101 COIL welcome bonus per new user

**Current Status:**
- ✅ COIL token contract complete with all features
- 📋 Smart-wallet provides good foundation with ERC-4337 and passkey auth
- 🚀 Ready for transformation to privacy-focused mobile wallet

**Total Tasks:** 42 items across 3 priority levels