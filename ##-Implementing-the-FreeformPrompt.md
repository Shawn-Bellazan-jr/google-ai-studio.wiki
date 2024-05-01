# Core Layer 

While the core layer typically focuses on business logic and data structures, and the UI is handled by the front-end, we can still define the essential elements and interactions of the FreeformPrompt within the core layer to guide the front-end implementation. Here's how you can approach it:

**1. Core Model:**

*   **FreeformPrompt Class:**
    ```C#
    public class FreeformPrompt : Prompt // Inheriting from a base Prompt class
    {
        public string Text { get; set; }  // The main text content of the prompt

        // Optional additional properties
        public List<Media> Media { get; set; } // To store images, videos, or other media
        public string TestInput { get; set; }  // For optional test input related to the prompt
    }

    // Supporting class for media
    public class Media 
    {
        public MediaType Type { get; set; } // Enum for Image, Video, Audio, File
        public string Source { get; set; }   // Path or URL to the media
    } 
    ```

**2. Core Logic (Services):**

*   **PromptService Interface:** Define an interface in the core layer that outlines the operations related to prompts. This promotes loose coupling and allows for different implementations. 
    ```C#
    public interface IPromptService
    {
        Task<FreeformPrompt> GetFreeformPromptById(int id);
        Task<int> CreateFreeformPrompt(FreeformPrompt prompt);
        Task UpdateFreeformPrompt(FreeformPrompt prompt);
        // ... other methods for managing prompts (delete, search, etc.)
    }
    ```

*   **PromptService Implementation:** Implement the `IPromptService` interface in the API or a separate Core project. This implementation will handle the actual data access and business logic using your chosen database and any necessary validation or processing.

**3. Front-end Implementation (Guidance from Core):**

*   **View Model:** Create a `FreeformPromptViewModel` in your .NET MAUI project that interacts with the `IPromptService` to retrieve, create, or update `FreeformPrompt` data. 
*   **View:**
    *   **Text Input:** Use a large text area or editor component for the main prompt text input, binding it to the `Text` property of the `FreeformPromptViewModel`.
    *   **Media Input:**
        *   Implement a mechanism for users to upload or specify media (images, videos, etc.). 
        *   Store the media information (type and source) in the `Media` property of the `FreeformPrompt` object.
        *   Consider using a library or component that handles media display and interaction within .NET MAUI.
    *   **Test Input:** Include an optional input field for test input, similar to the main text input.
    *   **Run Settings:**
        *   Create UI elements (dropdowns, sliders, etc.) for controlling run settings like model selection, token count, temperature, and stop sequences.
        *   These settings might be stored separately or associated with the `FreeformPrompt` depending on your design.
    *   **Data Binding:** Bind the UI elements to the corresponding properties in the `FreeformPromptViewModel` using data binding mechanisms provided by .NET MAUI.
    *   **Commands:** Implement commands in the `FreeformPromptViewModel` to handle user actions like saving the prompt, adding media, or triggering the generation process on Google AI Studio.

**4. Communication:**

*   The front-end `FreeformPromptViewModel` will use the `IPromptService` to communicate with the back-end API to perform CRUD operations and any necessary business logic.
*   The API will use the concrete implementation of `IPromptService` to interact with the database and handle the data persistence.

**Additional Considerations:**

*   **Validation:** Implement validation rules in the `FreeformPromptViewModel` to ensure data consistency and proper formatting.
*   **Error Handling:** Handle potential errors gracefully, providing feedback to the user through the UI.
*   **UI/UX Design:** Pay attention to the UI/UX aspects to create a user-friendly and intuitive interface for crafting freeform prompts. Consider using appropriate styling, layout, and interactive elements.
*   **Media Management:** Determine how media files will be stored (locally or on a server) and how they will be accessed and displayed within the application.

**Example (ViewModel):**
```C#
public class FreeformPromptViewModel : INotifyPropertyChanged 
{
    private readonly IPromptService _promptService;

    public FreeformPrompt Prompt { get; set; }

    // Commands for Save, Add Media, etc.

    public FreeformPromptViewModel(IPromptService promptService)
    {
        _promptService = promptService;
        // ... initialize Prompt and commands
    }

    // Methods to handle user interactions and API calls using _promptService
}```content_copyUse code with caution.﻿ 

**Remember that this is a high-level overview, and the specific implementation details will depend on your chosen technologies and design choices.** 