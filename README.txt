AETHERCINE CONTACT / NFC UPDATE

Files in this package:
- index.html: updated website source. The existing Contact section now contains the AetherCine logo, name, title, and a Save Contact button.
- assets/aethercine-logo-white.png: white transparent version of the supplied logo, suitable for the dark website.
- assets/AetherCine-Khristina-Misiuchenka.vcf: contact file downloaded by the Save Contact button.

Contact details:
Name: Khristina Misiuchenka
Title: Independent Creator
Phone: +1 559 484 8819 (formatted from the number in the original site code)
Email: khristina.fpv@gmail.com
Website: https://johnlnl.github.io/aethercine/

Site updates in this version:
- "Work with me" now scrolls directly to the "Request a video service" form.
- Location references in the website copy and request-form placeholder now say Anaheim, CA.

How to publish on GitHub Pages:
1. Make a backup of your current index.html.
2. Replace the repository's index.html with this package's index.html.
3. Upload both files from this package's assets folder into your repository's existing assets folder. Do not delete your other assets (for example assets/hero-loop.mp4).
4. Commit/push the changes and wait for GitHub Pages to publish.
5. Test the Save Contact button on an iPhone and an Android phone.

NFC setup:
Write this URL to your NTAG216: https://johnlnl.github.io/aethercine/#contact
The NFC chip stores only the URL. The contact information is downloaded from the VCF file on your website. You can update contact details later without reprogramming the NFC tag, as long as the NFC URL stays the same.
