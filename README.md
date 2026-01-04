# Bharat Business AI

Bharat Business AI is an Android app (Java, XML layouts, offline-first) designed for small Indian shopkeepers and businessmen.

## Purpose
- Track daily sales
- View business health score
- Manage Udhar (credit/debit) customers
- Maintain customer-wise ledger
- See sales history and graphs
- Grow business using simple insights

## Main Screens & Features
1. Splash Screen
   - Shows app logo and branding
   - Lightweight animation
   - Auto navigates to Dashboard

2. Dashboard (Home)
   - Today’s Sales (₹)
   - Business Health Score (0–100)
   - Buttons: Add Sales, View Result, Udhar Khata
   - Menu: Sales History, Graph View
   - Daily auto-reset logic for “Today Sales”

3. Add Sales
   - Enter today’s sales amount
   - Saves locally and updates dashboard

4. Result
   - Summarized performance and growth insights

5. Graph
   - Visual graph of sales history

6. Udhar Khata (Credit Ledger System)
   - Add customers
   - Individual customer ledger with Udhar (+) and Jama (–)
   - Color logic: Red (you will give money), Green (you will get money), Gray (settled)
   - Automatic balance calculation

7. Customer Ledger
   - Transaction list and total balance
   - Safe key handling for customer names

## Tech Stack
- Language: Java
- Platform: Android (Android Studio)
- UI: XML layouts
- Storage: SharedPreferences (local storage)
- Architecture: Activities + Adapters
- No backend / No login (offline-first)

## Design Goals
- Very simple UI for non-technical users
- Indian currency (₹)
- Fast & offline
- Minimal animations
- Professional but easy look
