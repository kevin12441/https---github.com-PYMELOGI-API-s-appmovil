# Blueprint: Flutter Auth App

## Overview

This document outlines the structure, features, and planned improvements for the Flutter authentication application.

## Current State (As of Initial Review)

### Purpose & Capabilities

The application is a basic Flutter project intended to provide a user authentication flow. It currently consists of a single login screen.

### Implemented Features

*   **Project Structure:** A standard Flutter project structure.
*   **State Management:** Uses the `provider` package for state management, with a dedicated `AuthProvider` to handle authentication state.
*   **Authentication Flow:**
    *   A `LoginScreen` with email and password fields.
    *   An `AuthService` that attempts to make a POST request to a hardcoded API endpoint for login.
    *   An `AuthProvider` to manage `isLoading`, `errorMessage`, and `isAuthenticated` states.
*   **Dependencies:**
    *   `flutter`
    *   `cupertino_icons`
    *   `http`
    *   `provider`

### Identified Issues

1.  **Non-functional API Endpoint:** `AuthService` points to `https://api.example.com/login`, which is a placeholder and will always fail.
2.  **No Post-Login Navigation:** The app does not navigate to a new screen after a successful authentication.
3.  **Generic Error Handling:** The error message on login failure is not specific.
4.  **Basic UI:** The UI is functional but lacks any custom styling or branding.

## Development Plan: Phase 1

### Goal

Transform the basic login flow into a functional and visually improved prototype.

### Actionable Steps

1.  **Simulate Authentication:**
    *   **File:** `lib/auth/services/auth_service.dart`
    *   **Action:** Modify the `login` method to remove the `http.post` call and replace it with a `Future.delayed` to simulate a network request. It will return a mock successful response without hitting a real API.

2.  **Create a Home Screen:**
    *   **File:** `lib/screens/home_screen.dart` (New file)
    *   **Action:** Create a simple stateful widget named `HomeScreen` that displays a welcome message and a "Logout" button.

3.  **Implement Authentication-based Navigation:**
    *   **File:** `lib/main.dart`
    *   **Action:** Modify the `MyApp` widget. It will consume `AuthProvider` to listen for changes in the `isAuthenticated` status.
    *   **Logic:**
        *   If `isAuthenticated` is `true`, display `HomeScreen`.
        *   If `isAuthenticated` is `false`, display `LoginScreen`.

4.  **Implement Logout Functionality:**
    *   **File:** `lib/auth/providers/auth_provider.dart` & `lib/screens/home_screen.dart`
    *   **Action:**
        *   Add a `logout()` method to `AuthProvider` that sets `_isAuthenticated` to `false`.
        *   Call this `logout()` method from the "Logout" button in `HomeScreen`.

5.  **Enhance Login Screen UI:**
    *   **File:** `lib/auth/screens/login_screen.dart`
    *   **Action:** Improve the visual design of the `LoginScreen` by:
        *   Adding a title and some descriptive text.
        *   Applying better styling to text fields (e.g., icons, rounded borders).
        *   Styling the login button for better visual appeal.
        *   Centering the form in a `Card` for a cleaner look.

