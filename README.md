# WORKSHOP 3 – CANNY EDGE DETECTION

## AIM
To implement the Canny Edge Detection algorithm using Python and OpenCV on a sample image to detect and identify the edges.

## ALGORITHM
1. Import the required libraries such as OpenCV and Matplotlib.
2. Read the input image using `cv2.imread()`.
3. Convert the original image into grayscale using `cv2.cvtColor()`.
4. Apply Gaussian Blur to remove noise from the image.
5. Apply the Canny Edge Detection algorithm using `cv2.Canny()`.
6. Use different threshold values to observe changes in edge detection.
7. Display the original image and detected edge images using Matplotlib.
8. Save the output images.

## PROCEDURE
1. Open Python IDE or Jupyter Notebook.
2. Import OpenCV and Matplotlib libraries.
3. Load the sample image into the program.
4. Convert the image into grayscale.
5. Apply Gaussian smoothing to reduce noise.
6. Perform Canny Edge Detection using different threshold values such as (50,100), (100,200), and (150,250).
7. Display the original image and edge-detected images.
8. Compare the results obtained using different threshold values.

## PROGRAM

## DEVELOPED BY : RAMKUMAR S
## REGISTER NUMBER : 212225240115

```python
import cv2
import matplotlib.pyplot as plt

# Read the image
img = cv2.imread("original_image.jpg")

# Convert BGR to RGB
original = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Convert to grayscale
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Apply Gaussian Blur
blur = cv2.GaussianBlur(gray, (5, 5), 0)

# Apply Canny Edge Detection
edges = cv2.Canny(blur, 100, 200)

# Different threshold values
edges1 = cv2.Canny(blur, 50, 100)
edges2 = cv2.Canny(blur, 100, 200)
edges3 = cv2.Canny(blur, 150, 250)

# Display images
plt.figure(figsize=(12, 8))

plt.subplot(2, 2, 1)
plt.imshow(original)
plt.title("Original Image")
plt.axis("off")

plt.subplot(2, 2, 2)
plt.imshow(edges2, cmap="gray")
plt.title("Canny Edge Detection")
plt.axis("off")

plt.subplot(2, 2, 3)
plt.imshow(edges1, cmap="gray")
plt.title("Threshold: 50, 100")
plt.axis("off")

plt.subplot(2, 2, 4)
plt.imshow(edges3, cmap="gray")
plt.title("Threshold: 150, 250")
plt.axis("off")

plt.tight_layout()
plt.savefig("parameter_comparison.png")
plt.show()

# Save edge output
cv2.imwrite("canny_output.png", edges)

print("Canny Edge Detection completed successfully!")
```

## OUTPUT

### Original Image:

<img width="469" height="329" alt="image" src="https://github.com/user-attachments/assets/f67198b1-7042-48df-8e96-47009eb29a63" />

### Canny Edge Detection:

<img width="462" height="333" alt="image" src="https://github.com/user-attachments/assets/298e5d02-e164-4bb5-a63a-b899dea68d7e" />

Threshold: 50,100

<img width="463" height="328" alt="image" src="https://github.com/user-attachments/assets/2d7d0d90-7a3f-4bae-af3e-5074b4f71ec6" />

Threshold: 150,250

<img width="455" height="326" alt="image" src="https://github.com/user-attachments/assets/ad8390b1-af30-4800-b2af-bb000986d34c" />


## RESULT
Thus, the Canny Edge Detection algorithm was successfully implemented using Python and OpenCV. The edges of the sample image were detected, and the effects of different threshold values were observed and compared.
