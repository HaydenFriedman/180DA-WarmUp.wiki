**Revisions done in bold**
# Introduction

Given the massive rise of wearable devices (wearables), “smart” homes, and other IoT devices in work, home, leisure, and health, there are new opportunities and challenges to tackle pressing problems for users with disabilities. These opportunities exist in two separate approaches: The development of assistive technologies catered towards users with disabilities and the development of new wearables that do not alienate users with disabilities and expand the potential market. Both approaches require a more holistic understanding of the user base and the unique challenges that exist in the wearable space. This is especially true in the modern day, where wearables are built to augment human abilities and senses which may not be possible for certain users with disabilities. Thus, the following article will analyze the importance of accessible design and key considerations and methods in the design of future wearables.

<p align="center">
<img src="https://www.yankodesign.com/images/design_news/2021/08/auto-draft/02_rehap_kamanchoi_assistivestroketech.jpg" alt="Assistive wearable for stroke patients." width="500"/>
</p>
<p align="center">
Rehap, a wearable for stroke patients to mirror muscle movements and train joint health [7].
</p>

# What is Accessibility?

As defined by the Interaction Design Foundation, accessibility is “the concept of whether a product or service can be used by everyone – however they encounter it” [1]. This is most often seen in legislation and design documents, which exists primarily to aid people with disabilities. **Before diving into the concept of accessibility, it is important to lay out a clear meaning of being disabled; For example, the United States Social Security Administration defines disability as the inability to complete some significant activity due to a mental or physical incapacitation that may cause death and continuously afflicts the individual in question for up to 12 months. Similarly, the Cornell School of Law defines disability as a physical or mental impairment that drastically hinders the major life activities of a person.** While we often consider “disabilities” as referring to a set of specific motor, visual, auditory, or learning impaired conditions, **as dictated by the scholarly and governmental institutions previously referred to,** the definition of disability is quite vague and all-encompassing. All people are disabled in some context or circumstance. Whether this is a broken leg, blurry eyes, seizures, or using your phone with one hand, a disability is simply a set of circumstances that has limited a person’s full ability. **This gap between the public perception of what it means to be disabled and the arbitrary definition of "ableness" to begin with is a topic tackled by scholars in Disability Studies. Though this field is becoming more popular, it is important that the public and especially industries in technology reinforce a humanities-informed approach to implementing engineering solutions to aid as much of society as possible. Stringent definitions of what is and isn't normal create dangerous precedents and biases that segregate marginalized populations from the potential benefits of technology. This in conjunction with the already vague and frankly useless official definitions of disability leads to the proposition that industries must shift their focus from a "disabled" approach that actively pursues compatibility with certain handicaps after the fact to one that emphasizes a normal, functioning product is one that the most amount of people can use at the offset.** Thus accessibility, and by extension accessible design, centers itself around building systems that alienate as few groups of people as possible. 
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRWNPVjzyTrjNaXA22AUL99dQBDtAqtovGhjw&usqp=CAU)


**Citizens protesting over injustices brought about public and legislative perceptions of normalcy and disabledness**
<p align="center">
<img src="https://www.searchenginejournal.com/wp-content/uploads/2021/08/web-accessibility-best-practices-for-the-human-experience_-when-we-can-help-6110def593cbe-sej.jpg" alt="Graphic of different users with disabilities conversing" width="1000"/>
</p>
<p align="center">
Users with disabilities conversing [8].
</p>

# Accessibility in Wearables

Wearables host a unique set of challenges in the context of accessibility. Given the heavy reliance on different parts of the human body either for attachment or interaction purposes, it is extremely likely that users with certain disabilities can be alienated by the underlying design of the system. Take, for example, someone with cerebral palsy. Their body burns energy at a much higher rate compared to able-bodied individuals with a uniquely personal set of gait, posture, and movement patterns. Thus, attaching wearables to their limbs may be too heavy or difficult for them to use. Stories like this have become commonplace as wearables have become a fact of daily life. Certain companies like Apple [2] and Fitbit [3] have integrated accessibility features like gentle taps for notifications and gesture-based screen readers as a core part of their marketing plan. **For example, Fitbit attempts to cater its products to individuals without the use of their legs. Sandile, a South African athlete who suffered a motorcycle accident, was able to continue his pursuit of fitness utilizing the unique features of Fitbit watches, highlighting how the company's wearable technology can encompass fringe communities i.e. those who only have control of their upper-body. Additionally, Apple watches implement a wheelchair mode to allow users to track activity based on pushing and rolling rather than steps, and they also come onboard with a Siri voice assistant to address the needs of severely immobilized users. Despite these examples of companies attempting to achieve accessibility,** critics say these features fail to serve the real and more complex needs of communities with disabilities, shifting resources from researching different human bodies and needs into unique marketing pieces designed to show off the technology over the human impact. **Furthermore, social care assessments dictate that the cost of technology is now considered a disability expense, meaning these companies that hold a chokehold on the wearable market harm their customer base when they half-heartedly adopt accessibility as a means to implement gimmicks and demand higher prices for them. [12]**

The alienation of users with disabilities extends far beyond just an inability to use common wearables. As recent research has shown, the recent rise of “bring-your-own-data” initiatives where users donate FitBit data to research has demonstrated a signification reduction in diversity in race and socioeconomic status [4]. Disability status is highly correlated with these systems, signifying that the widespread adoption of FitBits can actively hurt future research into disabilities, class, and race. Thus, the impact of accessible designs in wearables extends far beyond the marketplace.

<p align="center">
<img src="https://i.ytimg.com/vi/QmdQTCc9p48/maxresdefault.jpg" alt="User in a wheelchair during pullups" width="800"/>
</p>
<p align="center">
Sandile, a person in a wheelchair who was a key success story for a FitBit marketing campaign centered around accessibility features [9].
</p>

# Accessible Design in Digital Interfaces

Wearables often come hand in hand with digital interfaces or web applications for general usage. **As a baseline, the U.S. Americans with Disabilities Act lays down rudimentary guidelines for websites to comply with to avoid discrimination against impaired users. However, this document is very general and fails to provide in-depth direction for digital interfaces specifically, as it applies to all areas of public life, and leaves the extent of accessibility largely in the hands of the designer; without a comprehensive protocol for creating accessible digital media, following the ADA alone may leave many creators struggling to construct an inclusive and encompassing interface.** Fortunately, there exists a highly detailed set of guidelines to better designing more accessible web interfaces which can be directly transferrable to digital interface design in wearables from the [Web Accessibility Initiative](https://www.w3.org/WAI/standards-guidelines/wcag/). It is vital that we consider these at the start of the design process to build a more cohesive and integrated system with accessibility concerns addressed right at the start. Furthermore, we can consider accessibility as removing barriers to entry. For example, someone with a visual impairment may not be able to read text. However, if your text is formatted properly, they can use screen reading technologies to still understand what you are saying. Thus, considerations for the target audience and potential barriers of entry are essential to identifying and solving accessibility problems in your design. A select number of potential solutions to accessibility problems are listed below to help you begin brainstorming:

- Consistent header tags in HTML and CSS which do not skip levels can help screen readers more accurately organize text.
- Don’t refer to a color. If someone is color-blind, this can be completely unusable. Instead, refer to shapes and forms to guide the user which are universal properties.
- Test if your application works through keyboard alone. People with motion disabilities may use alternative methods to use the cursor. We want to make sure that your systems can be used without needing the mouse at all to best enable as many users as possible. 
- Offer transcriptions and video captions for people with hearing impairments. 

Some potential tools for analyzing the accessibility of your application include:
- [WAVE]( https://wave.webaim.org/) – Evaluates overall level of accessibility in a web application. **Identifies Web Content Accessibility Guideline errors and emphasizes manual, human assessment of content. Generates a detailed report containing scores outlining a website's compatibility with disabled users relative to existing websites.**
- [Color Oracle]( https://colororacle.org/) – Simulates different types of color blindness. **Compatible with most operating systems and allows creators to easily design visual interfaces for color-blind individuals by providing perspectives of common color impairments.**
- [Color Check](https://www.oss-usa.com/color-check-ada-image-compliance) – Evaluates the ADA compliance of image elements.

<p align="center">
<img src="https://www.w3.org/WAI/intro/specs.png" alt="Diagram of accessibility guidelines in the web" width="500"/>
</p>
<p align="center">
A diagram of how accessibility guidelines interface with various parts of the web design process [10].
</p>

![](https://www.dreamhost.com/blog/wp-content/uploads/2021/07/eca097ea-7cb0-42f7-9a33-4eca892df207_Web-Accessibility-Examples-to-Inspire-You-DreamHost-2.jpg)

**BBC's streaming website provides an example of a navigatable interface with accessible visuals**

# Considerations for Physical Wearable Design
The following is a list of considerations that developers should take into account during the design process. Developers should take careful consideration of the type of sensing, input/outputs, and locations these devices are worn. Visualizations like body maps can also help to break down these questions and address key areas of concern [5].

Proxemics- the perception of self-size which can indicate how far from the body a wearable device may extend and still be a part of the user’s awareness. 
- Self-perceived size differs depending on the body limitations of the user. For instance, people in wheelchairs have a much different self-perceived chair due to their relative size (lower and wider) and posture.

Weight Distribution – Heavier objects are more comfortably carried in some parts of the body over others.
- People respond to pressures from weight differently. Even if placing something heavy on the chest is the most efficient, people with back injuries may find that this is too uncomfortable and difficult. 
- Light weight can make wearable technologies much more usable to a wider audience (elderly, children, medical conditions, etc.)

Body Motion – Wearables should strive to limit motion as little as possible.
- Wearables should try to avoid the joints as much as possible [6].
- Rigid objects should be adhered to the outside of joints so that they do not stretch out the surrounding skin. 
- Movement sensing offers a privacy-centric approach to monitoring a disability as it can be position-agnostic. It is still vital for some degree of consideration on the position to collect the most accurate data. 

Haptics – Wearables often use vibrations as a notification. This is especially pertinent in disabled populations where touch and touch sensitivity are vital alternatives to traditional notifications.
- Consider the sensitivity of the area where the wearable is placed.
- Consider haptics as an alternative or supplement to common notification methods that use visual or audio cues. 

**An example of technology that attempts to satisfy these guidelines for the sake of accessibility is the Envision-Google Smart Glasses [11]. The goal of creating this wearable was to enable visually impaired users to dynamically interact with their surrounding environment through access to otherwise unattainable visual information. The streamlined design of the product demonstrates cognizance of the weight distribution and body motion considerations with regard to disabled users. Additionally, the integration of artificial intelligence and computer vision in the product facilitates the procession and audible announcement of visual stimuli. Though this article is not sponsoring this product, the Smart Glasses wearable demonstrates how large corporations can successfully create technologically powerful wearables with accessibility as a primary goal.** 

![](https://assets-global.website-files.com/5ac150ab7e9bbe927474fbde/5e619e81280007dd34c79296_ai%20bg-poster-00001.jpg)
**Envision Smart AI Glasses provide an example of an inclusive wearable**

**Existing wearables can become compatible with a wider demographic by abiding by these guidelines; The Oculus Quest Virtual Reality Goggles is one such gadget, and though it offers some accessible features it can make its design more inclusive. The physical enclosure of the product could take into consideration individuals with particular sensitivities, becoming more lightweight and gentle to wear. Similarly, the proxemics of the device should also be more fine-tuned for motor-impaired users who require certain appliances for mobility such as wheelchairs or prosthetics.**





<p align="center">
<img src="https://www.clintzeagler.com/wp-content/uploads/2017/08/weight-forpapers-1024x408.jpg" alt="A body map of weight distribution" width="1000"/>
</p>
<p align="center">
An example body map of weight distribution. Different regions of the body are colored based around the amount of weight that can be placed in the area before discomfort [5].
</p>



# Conclusion
This article has established both the need for accessible design and considerations to achieve a more accessible system. Through each consideration, the developer should keep in mind that accessibility is fluid given the target audience of the wearable. **It is also important to note that as society becomes technologically more advanced, breakthroughs should be used to make accessibility a ubiquitous quality. Artificial intelligence has already displayed potential in this endeavor through self-driving cars and the previously discussed smart glasses, though industries must adopt a perspective similar to the disability studies lens discussed previously.** Thus, take the listed ideas not as fact but as places to start your research on how to identify potential accessibility concerns and solve them. 

# References
[1] https://www.interaction-design.org/literature/topics/accessibility

[2] https://support.apple.com/en-us/102253

[3] https://www.youtube.com/watch?v=QmdQTCc9p48

[4] https://www.healthcareitnews.com/news/access-wearables-could-become-social-determinant-health-researchers-warn 

[5] Zeagler, Clint. 2017. “Where to Wear It : Functional , Technical , and Social Considerations in On – Body Location for Wearable Technology 20 Years of Designing for Wearability.” In International Symposium on Wearable Computers. Maui, Hawaii. doi:10.1145/3123021.3123042.

[6] Gemperle, Francine & Kasabach, Chris & Stivoric, John & Bauer, Malcolm & Martin, Richard. (2000). Design for Wearability.

[7] https://www.yankodesign.com/2021/08/30/this-wearable-assistive-device-designed-to-help-stroke-patients-relearn-muscle-movements-is-modular-and-adaptable/

[8] https://www.searchenginejournal.com/web-accessibility-best-practices/415631/

[9] https://www.youtube.com/watch?v=QmdQTCc9p48

[10] https://www.w3.org/WAI/intro/components-desc.html

**[11] https://www.letsenvision.com/glasses**

**[12]https://9to5mac.com/2023/08/02/iphone-and-apple-disability-expenses/**
