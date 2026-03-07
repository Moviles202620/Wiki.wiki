## Value proposition

Goatly centralizes and structures the occasional jobs process at Uniandes into a single digital platform that offers:
* Transparency in hours, status, and payments.
* Reduced friction in application and review.
* Intelligent matching between profiles and job postings.
* Data-driven institutional visibility.

**Differentiator:**

* Centralization (a single source of truth)
* Real-time tracking
* Analytical dashboards
* Complete end-to-end flow (posting → application → review → acceptance)

## How do the smart features help generate value?

Smart features generate value by improving how students discover and apply for occasional jobs within the university. Instead of manually searching through emails or websites, the system can recommend job opportunities that match the student’s profile, including skills, academic program, and availability.

### Personalized Job Recommendations
The application analyzes student profile information to recommend relevant job opportunities. This reduces the time students spend searching and increases the likelihood of finding positions aligned with their qualifications.

### Smart Notifications
Students receive notifications when new opportunities match their profile or when the status of their application changes. This reduces uncertainty and improves transparency in the application process.

### Intelligent Candidate Filtering
For professors and job providers, the platform helps identify the most suitable candidates through filtering mechanisms based on relevant criteria such as skills, semester, or experience. This simplifies the evaluation process and reduces the time needed to review applications.

Overall, smart features create value by making the hiring process **faster, more personalized, and more transparent** for both students and job providers.

---

## How do the CAS features help generate value?

Context-Aware System (CAS) features generate value by adapting the behavior of the application according to the user's context and situation.

### Context-Based Job Recommendations
The system uses contextual information such as the student's academic schedule, availability, and academic profile to recommend appropriate job opportunities. This ensures that students receive opportunities they can realistically perform.

### Schedule Awareness
By considering class schedules and availability, the platform can prevent students from applying to jobs that conflict with their academic responsibilities. This helps maintain a healthy balance between work and study.

### Role-Based System Behavior
The application adapts its interface and functionality depending on the user's role (student or job provider). Each type of user receives tools and information relevant to their responsibilities within the platform.

By leveraging contextual data, CAS features improve **relevance, usability, and decision-making**, creating a more efficient job matching ecosystem inside the university.

## Aspects of the UI/UX design

### **Colour palette and its rationale**

We chose an institutional yellow as the primary color because it conveys energy, action, and approachability, while also aligning with the university’s identity. The predominant use of neutral backgrounds improves readability and reduces visual fatigue. Status colors (green and red) follow universal conventions for immediate feedback.
<img width="718" height="412" alt="image" src="https://github.com/user-attachments/assets/74d1b370-6d18-420c-89ab-caa324625cc7" />

---

### Font Hierarchy

*Titles:* Inter Bold, 24-32sp, height 1.2 - Used for screen titles and major headings  

*Subtitles:* Inter Medium, 16-18sp - Used for section headers and important text  

*Body Text:* Inter Regular, 14-16sp - Used for descriptions and general content  

*Button Text:* Inter SemiBold, 16sp - Used for interactive elements  

*Labels:* Inter Medium, 12-14sp - Used for form labels and metadata  

In Flutter: The project uses Google Fonts with the Inter font family for a modern, clean aesthetic.

In Kotlin: The project uses svg images as taken from the react files. It uses exactly the same icons seen on the mockup, and the files can be seen in the art/lucide in the proyect folders.

---

### Icons and Images

*Consistent Icon Sizing:*  
24dp for standard icons, 32dp for feature icons

*Color Harmony:*  
Icons use the established color palette

*Semantic Usage:*  
Icons have clear meaning and proper accessibility labels

In Flutter: The project uses Material Icons for consistency with Material Design 3

---

### **UI prototype**

 - [Link to Figma - Admin Prototype](https://www.figma.com/make/jAk3wZ8R2VrD6nQIKWMPtH/Crear-prototipo-con-im%C3%A1genes?fullscreen=1&t=gOznUURD2RTwPPoC-1&preview-route=%2Fperfil)
 - [Link to Figma - Student Prototype](https://www.figma.com/make/4n5iU1mfHrWR9VuY3Zywlb/Vista-Estudiante-Goatly?fullscreen=1&t=OxTn97ZOSXUS86QS-1)
---
### **Navigational patterns**

#### Persistent Bottom Navigation

- 4 Primary Tabs: Home, Map, Create, Profile.
- Selected State: Forest green color for active tab.
- Icons: Material icons with semantic meaning.
- Badge Support: Ready for notifications/counters.

#### Forward Navigation

- Tap Actions: Cards and buttons navigate to detail screens.
- Deep Linking: Support for direct links to experiences.
- Context Preservation: State maintained across navigation.

#### Backward Navigation

- Android Back: Properly handles system back gesture.
- AppBar Back: Consistent back arrows in detail screens.
- Modal Dismissal: Swipe-to-dismiss for bottom sheets.

#### Feed Navigation

- Home page feed: Continuous stream of scrollable content for navigation through exploration.

---

### Flutter & Kotlin Implemented Views

* [Flutter](https://github.com/Moviles202620/Flutter-G25)
* [Kotlin](https://github.com/Moviles202620/Kotlin-G25)