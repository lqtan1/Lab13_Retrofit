# Project Plan

Implement an Android app in Java that uses Retrofit and Gson to fetch posts from a REST API and display them in a RecyclerView, following Material Design 3 and edge-to-edge guidelines.

## Project Brief

# Project Brief: Lab13-Retrofit (Java Edition)

A professional Android application built using **Java** that fetches and displays post data from the JSONPlaceholder API.

### Core Requirements
*   **Language**: Java.
*   **Network Library**: Retrofit with Gson Converter.
*   **Data Model**: Java class `Post` to map JSON data.
*   **API Interface**: `ApiService` defining a `GET` method for posts.
*   **UI Components**: `RecyclerView` to display the list of posts.
*   **Design**: Material Design 3, vibrant color scheme, and Edge-to-Edge display.
*   **Functionality**: Fetch a list of posts from `https://jsonplaceholder.typicode.com/posts` and show them in the list.

### Deliverables
*   Updated `build.gradle` with Retrofit and Gson.
*   Java source files: `Post.java`, `ApiService.java`, `RetrofitClient.java`, `PostAdapter.java`, and `MainActivity.java`.
*   Layout XML files for the activity and list items.
*   Adaptive icon and Material 3 theme configuration.

## Implementation Steps
**Total Duration:** 16m 1s

### Task_1_SetupDependencies: Add Retrofit Gson converter to dependencies, add Internet permission to AndroidManifest.xml, and define Material 3 vibrant color scheme.
- **Status:** COMPLETED
- **Updates:** Successfully completed Task_1_SetupDependencies.
- **Acceptance Criteria:**
  - Retrofit and Gson converter added to build.gradle.kts
  - INTERNET permission added to AndroidManifest.xml
  - Material 3 color palette defined in colors.xml/themes.xml
- **Duration:** 10m 42s

### Task_2_NetworkLayer: Implement the network layer in Java including the Post data model, ApiService interface, and RetrofitClient singleton.
- **Status:** COMPLETED
- **Updates:** Successfully implemented the network layer in Java.
- **Acceptance Criteria:**
  - Post.java correctly maps JSON fields
  - ApiService.java defines GET /posts method
  - RetrofitClient.java initializes Retrofit with Gson converter
- **Duration:** 29s

### Task_3_UIDesign: Create XML layouts for the main activity and RecyclerView items using Material Design 3 components and edge-to-edge support.
- **Status:** COMPLETED
- **Updates:** Successfully completed Task_3_UIDesign.
1. Created activity_main.xml with CoordinatorLayout, AppBarLayout, MaterialToolbar, and RecyclerView.
2. Created post_item.xml with MaterialCardView, textViewTitle, and textViewBody using M3 styles.
3. Implemented PostAdapter.java to bind data to the RecyclerView. (Note: PostAdapter was part of Task 4 in the plan, but it was implemented here to complete the UI flow).
4. Ensured layouts follow M3 guidelines and are ready for edge-to-edge.
- **Acceptance Criteria:**
  - activity_main.xml contains a RecyclerView
  - post_item.xml designed with M3 CardView or similar
  - Edge-to-edge layout configuration applied
- **Duration:** 4m 50s

### Task_4_AppLogic: Implement PostAdapter.java and MainActivity.java to fetch data from the API and display it in the RecyclerView.
- **Status:** IN_PROGRESS
- **Acceptance Criteria:**
  - PostAdapter.java correctly binds Post data to views
  - MainActivity.java handles API call and error states
  - MainActivity.kt is replaced with MainActivity.java
- **StartTime:** 2026-03-18 15:31:04 ICT

### Task_5_FinalVerify: Configure the adaptive app icon and perform a final run to verify stability and requirement alignment.
- **Status:** PENDING
- **Acceptance Criteria:**
  - Adaptive icon generated and set
  - App fetches and displays data correctly
  - No crashes observed
  - Build pass and all existing tests pass

