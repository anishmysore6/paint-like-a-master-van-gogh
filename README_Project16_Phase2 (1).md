# ENGR-126 — Project 16: Paint Like a Master (Van Gogh)

ENGR-126 · Vibe Coding with AI · VCU College of Engineering · Project 16

This Google Colab cell prepares a collection of Vincent van Gogh paintings for the project's style-training workflow. It checks painting information from Wikimedia Commons, downloads eligible images, removes likely duplicates, creates full-view images and close-up brushwork crops, and saves captions and dataset reports.

**Important:** This is the **Phase 2 dataset-preparation cell**. It does not train the AI model or create the LoRA.

| **Job** | **Tool used** | **Where it runs** |
| -------------------------------- | -------------------------------- | -------------------------------- |
| Store project images and files | Google Drive | Google Colab |
| Retrieve painting information | Wikimedia Commons API | Online |
| Download painting images | `requests` and Wikimedia Commons | Google Colab |
| Check image details and duplicates | Python, Pillow, NumPy | Google Colab |
| Create brushwork crops | Pillow and OpenCV | Google Colab |
| Preview the dataset | `matplotlib` | Google Colab |

## What the code does

1. Connects to Google Drive so project files can be saved beyond the current Colab session.
2. Requests information about each listed painting from the Wikimedia Commons API.
3. Checks available license, artist, date, and image-size information.
4. Excludes paintings that fail the checks and records the reason.
5. Downloads eligible paintings, reusing files already saved in the project folder when possible.
6. Compares image fingerprints to identify likely duplicates.
7. Creates one square full-view image and attempts to create close-up crops that show brushwork.
8. Rejects crops that do not meet the minimum detail score.
9. Writes a caption for each training image.
10. Saves CSV and JSON manifests and displays preview grids.

## Requirements

- **Google Colab** (the code uses Colab-specific Google Drive features)
- An internet connection to access Wikimedia Commons and download images
- A Google account if you want to save the project in Google Drive
- The Python packages below:

| **Package** | **Purpose** |
| -------------------------------- | -------------------------------- |
| `requests` | Sends requests to the Wikimedia Commons API and downloads images |
| `Pillow` (`PIL`) | Opens, resizes, crops, and saves images |
| `matplotlib` | Displays painting and crop preview grids |
| `numpy` | Supports image fingerprint and image-processing calculations |
| `opencv-python` (`cv2`) | Calculates the detail score used to filter crops |

Google Colab commonly includes these packages. If an import error says a package is missing, install it in a separate Colab cell with `!pip install package-name`, then rerun the main cell.

**A GPU is not required** for this Phase 2 cell.

## Google Colab Runtime Configuration

Before running the code, configure the Google Colab runtime with these settings:

| Setting | Required value |
|---|---|
| **Runtime type** | Python 3 |
| **Hardware accelerator** | T4 GPU |
| **Runtime version** | 7.2026 |

## Setup and running

1. Open [Google Colab](https://colab.research.google.com/).
2. Create a new notebook or open your Project 16 notebook.
3. Add a code cell.
4. Paste the complete Phase 2 code into **one cell**.
5. Review the settings near the top of the code if you want to customize the dataset.
6. Run the cell.
7. If prompted, authorize Google Drive access.
8. Wait for the Wikimedia checks, downloads, image processing, report, and previews to finish.

The cell prints a dataset report when processing is complete. It includes the number of paintings used and excluded, the number of brushwork crops kept and rejected, and the total number of training images created.

## Settings

The settings are at the beginning of the code. Change these values before running the cell.

| **Setting** | **What it controls** |
| -------------------------------- | -------------------------------- |
| `PROJECT_DIR` | Google Drive folder where the project files are saved. |
| `USE_GOOGLE_DRIVE` | `True` saves to Google Drive. `False` saves to temporary Colab storage. |
| `NUM_PAINTINGS` | Target number of paintings to use. Spare paintings can fill gaps if main paintings fail checks. |
| `DOWNLOAD_WIDTH` | Requested width of the downloaded Wikimedia thumbnail. |
| `CROPS_PER_PAINTING` | Number of close-up crops attempted for each painting. |
| `CROP_FRACTION` | Controls the size of each crop relative to the painting's shorter side. |
| `TRAIN_RESOLUTION` | Width and height of each square training image. The default is 512 × 512. |
| `MIN_DETAIL` | Minimum detail score required for a crop to be kept. |
| `DUPLICATE_DISTANCE` | Fingerprint distance threshold used to identify likely duplicate images. |
| `YEAR_RANGE` | Allowed date range for the metadata check. The default is 1888–1890. |
| `TRIGGER_WORD` | Special word included in the captions for the style the LoRA will learn. |
| `SEED` | Random seed used to make crop selection reproducible. |

For example, changing `NUM_PAINTINGS = 24` to `NUM_PAINTINGS = 30` sets a target of 30 paintings. You may need to add more entries to `PAINTINGS` if the list does not contain enough eligible images.

## Adding or changing paintings

The `PAINTINGS` list contains the paintings the script will check. Each entry has the following information:

| **Field** | **Purpose** |
| -------------------------------- | -------------------------------- |
| `file` | Exact Wikimedia Commons file name. |
| `title` | Painting title used in the report and file names. |
| `year` | Year recorded in the project's painting list. |
| `museum` | Museum or collection information recorded in the list. |
| `subject` | Short description used to create the training caption. |
| `spare` | Optional setting. `True` marks a backup painting used only when needed to fill gaps. |

To add a painting, add another dictionary entry to `PAINTINGS`. Make sure the Wikimedia Commons file name is correct. The year and subject are also used in the dataset record and captions, so review them carefully.

## Image verification

The script checks the available Wikimedia Commons metadata before using a painting.

| **Check** | **What happens if it fails** |
| -------------------------------- | -------------------------------- |
| License | The image is excluded if the license is not marked as public domain or an accepted equivalent by the script's check. |
| Artist | The image is excluded if available artist metadata identifies someone other than Van Gogh. |
| Date | The image is excluded if available date metadata falls outside the configured year range. |
| Image dimensions | The image is excluded if either dimension is below 800 pixels. |
| File availability | Missing files or failed downloads are excluded. |
| Duplicate detection | A likely duplicate is excluded from the final collection. |

Some Commons records do not include artist or date metadata. When that information is missing, the script records a note rather than automatically rejecting the image. A passed check is not a substitute for reviewing the source and rights information yourself.

## Manual image uploads

If the Commons API cannot be reached or a painting cannot be downloaded, you can use the manual-upload folder.

1. Open the project folder in Google Drive.
2. Navigate to `ENGR126_Project16/dataset/manual_uploads`.
3. Upload the image files into `manual_uploads`.
4. Run the Phase 2 cell again.

**Important:** Manually uploaded images do not go through the same Wikimedia Commons metadata checks. The manifest marks them as manual uploads and reminds you to confirm that each image is a public-domain Van Gogh painting from 1888–1890.

## Output files

With the default settings, the project is saved in `MyDrive/ENGR126_Project16/`.

| **File or folder** | **Contents** |
| -------------------------------- | -------------------------------- |
| `dataset/originals/` | Downloaded original painting images. |
| `dataset/manual_uploads/` | Images added manually as a backup. |
| `dataset/train_512/` | Square full-view training images and accepted brushwork crops. |
| `dataset/train_512/metadata.jsonl` | Captions associated with the training images. |
| `dataset/manifest.csv` | Spreadsheet-friendly report of the paintings and their results. |
| `dataset/manifest.json` | Detailed JSON report, including settings and painting information. |

The folder structure looks like this:

```text
ENGR126_Project16/
└── dataset/
    ├── originals/
    ├── manual_uploads/
    ├── train_512/
    │   └── metadata.jsonl
    ├── manifest.csv
    └── manifest.json
```

If `USE_GOOGLE_DRIVE` is `False`, or Drive cannot be mounted, files are saved under `/content/ENGR126_Project16` in the Colab runtime instead.

**Files saved only under `/content` can be lost** when the Colab runtime disconnects or resets. Use Google Drive if you want the files to persist.

## Important notes

- This cell prepares the dataset. It does **not** train the model.
- The script clears and rebuilds the files inside `train_512` each time it runs. Back up anything important in that folder before rerunning the cell.
- Downloaded original paintings are stored separately in `originals`.
- Spare paintings are considered when the main list does not provide enough usable images.
- Check `manifest.csv` to see which paintings were used, excluded, or not needed and why.

## Troubleshooting

| **Problem** | **What to try** |
| -------------------------------- | -------------------------------- |
| Google Drive does not connect | Complete the Google authorization prompt. If mounting fails, rerun the cell. |
| Wikimedia Commons API cannot be reached | Check your internet connection and try again later. Wikimedia may temporarily limit requests. |
| A painting cannot be found | Check the exact Commons file name in `PAINTINGS`. |
| Fewer paintings are used than expected | Review the exclusion reasons in the printed report and in `manifest.csv`. Add suitable images to `manual_uploads` if needed. |
| A Python package is missing | Install the missing package in a separate Colab cell with `!pip install package-name`, then rerun the main cell. |
| Files disappear after Colab closes | Make sure `USE_GOOGLE_DRIVE = True` and confirm that the files are being saved in your Google Drive project folder. |
| The `train_512` folder no longer contains previous images | The script rebuilds this folder each run. Restore a backup if you need the previous generated images. |
