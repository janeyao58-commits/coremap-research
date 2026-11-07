# CoreMap research-processing edition

Independent deployment of the original CoreMap interface with the user-confirmed research registration procedure. The existing app is not replaced.

Run: `streamlit run coremap_original.py` (Python 3.11).

## Processing

Source: `GLZ_166_Rerun_ROI.py`; SHA-256 is recorded in RESEARCH_SOURCE.json.

* CBF, core and the MNI152 T1 1-mm brain reference are reoriented to RPI.
* ANTs Rigid is followed by SyN initialized with the returned Rigid transform. The other registration arguments use ANTs defaults, as in the source.
* No additional 2-mm input resampling, percentile clipping, or website-specific iterations/metrics are used. Registration seed is fixed to 20260921 and worker ITK threads to one. ANTsPy 0.6.3 is configured through ants.config.set_ants_deterministic(on=False, seed_value=20260921), preserving Rigid and SyN rather than switching to Repro transforms.
* The core is transformed with genericLabel, using SyN's returned transform list without adding the initializer again.
* Atlases are aligned to the reference with genericLabel when needed. Core and regional volumes count mask values greater than zero times reference voxel volume.
* AAL/JHU implement the source's quantification. The existing Brainnetome atlas is quantified using the same rule; the source itself does not include Brainnetome.
* Original HTML/CSS/JavaScript, model coefficients and input/output controls are preserved byte-for-byte in coremap_original.py and dist/models.json.
* Global temporary-directory deletion in the batch script is not copied. Each web job has isolated storage and output paths.

## Validation limits

Validation uses a real local image and compares the archived function against the adapted backend using the same computed transforms. This checks registration arguments and AAL/JHU/total quantification, not exact replication of every historical cohort measurement. ANTs registration may vary across repeated runs, library versions and machines. Full-speed measurements for this edition must be measured again rather than reusing the earlier website benchmark.

## Deployment

Deploy coremap_original.py from this repository to a separate Streamlit app. Keep the previous app and its repository unchanged. Required templates are under templates/; the frozen model bundle is dist/models.json. Dependencies are pinned in requirements.txt. Patient images and local validation output are not part of this repository.

The unchanged UI requires visual review of registration before prediction. Files are temporary and jobs are session-scoped. Third-party templates retain their original terms.
