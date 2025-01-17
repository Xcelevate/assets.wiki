After a thorough evaluation of various LMS tools, we have decided to narrow our scope to open-source solutions. This choice is driven by two key factors: the accessibility of source code, which allows for customization to meet specific requirements, and the cost-effectiveness, as these tools are available free of charge.

Following our assessment, we have identified three open-source LMS tools that best align with our requirements:
1. Chamilo ([https://chamilo.org/en/](https://chamilo.org/en/))
2. Moodle ([https://moodle.com/](https://moodle.com/))
3. Open EDX ([https://openedx.org/](https://openedx.org/))

The following link provides a top-level feature comparison of the three open-source LMS tools we identified. This comparison highlights the key functionalities and capabilities of each platform, helping us determine the best fit for our needs:
https://elearningindustry.com/directory/compare/learning-management-systems/chamilo-vs-moodle-vs-open-edx

## Chamilo - 
While all three open-source LMS tools largely meet our [requirements](https://github.com/Xcelevate/assets/wiki/LMS), a detailed investigation led us to rule out Chamilo for the following reasons:
1. Complicated UX: The user interface is outdated and has not seen significant improvements in years, necessitating a redesign.
2. Legacy Technology: Chamilo is developed in PHP, which does not align with our preferred go-forward technology stack.
3. Limited Plugins: The platform lacks an extensive library of plugins, limiting its integration capabilities.
4. No Proctoring Support: Chamilo does not offer built-in support for proctoring, which is a critical requirement.
5. Mobile Limitations: The platform does not provide a satisfactory experience for mobile users.
Given these factors, we have excluded Chamilo from our shortlist.

## Moodle vs Open EDX -  [Differences between Moodle and the Open edX Platform](https://www.youtube.com/watch?v=uFdWM1a44C8)
Both Moodle and EDX meet all our critical requirements, including:
1. Course and Exam Creation
2. User Management (admin/teacher/student)
3. Plugins for Zoom and MS Teams Integration
4. Proctoring Support
5. Mobile Learning Support
However, there are notable differences between the two that can influence our decision-making:
### Advantages of Moodle:
1. Established User Base: Being older, Moodle has a large and active community of code contributors.
1. Plugin Ecosystem: Moodle supports inbuilt plugins like H5P for course creation, enhancing its usability.
1. Community Support: There is a wealth of resources, including study materials, forums, and YouTube tutorials, for troubleshooting and learning.
1. Offline Learning: Moodle provides comprehensive offline learning capabilities, unlike EDX, which is still developing this feature.
### Advantages of EDX:
1. Modern Technology: EDX is developed in Python and incorporates cutting-edge technologies like Docker and Kubernetes, which enhance scalability and ease of management.
1. Future-Ready Architecture: Its tech stack positions it as a forward-looking solution that aligns well with modern infrastructure requirements.
### Key Consideration:
Moodle's reliance on PHP could be a drawback as it may not align with our long-term technology strategy, whereas EDX's modern tools and architecture make it a strong candidate for scalability and innovation.