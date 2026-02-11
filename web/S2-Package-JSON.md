# Version Ranges

In a package.json file, version ranges use semantic versioning (SemVer) rules and special characters to define which package versions are acceptable for installation. This allows for flexibility (receiving bug fixes and new features) while preventing unexpected breaking changes.

The main version range specifiers are:

| Symbol 	   | Rule	                           | Example	 | Allowed Versions |
|------------|---------------------------------|----------|------------------|
| ^ (Caret)	 | Allows updates that do not modify the left-most non-zero digit in the version number.|This typically means accepting new minor and patch releases, but not major ones (for versions ≥1.0.0).	|^1.2.3	>=1.2.3 <2.0.0 (e.g., 1.3.0, 1.4.5 are fine, but 2.0.0 is not)|
| ~ (Tilde)	 | Allows updates to patch releases only, provided the minor version is specified.	~1.2.3	>=1.2.3 <1.3.0 (e.g., 1.2.4 is fine, but 1.3.0 is not) 
| (None)	    | Specifies an exact version only. |	1.2.3	|Exactly 1.2.3|
| * or x	    | Matches any version (wildcard).	|* or 1.2.x	|Any version (or any patch version for 1.2.x)|
  
## Other Specifiers

You can use other operators for more complex ranges:
- Inequalities: >, <, >=, <= (e.g., >=1.0.0 <2.0.0 is a common range)
- Hyphen: Specifies an inclusive range (e.g., 1.0.0 - 2.0.0 means >=1.0.0 <=2.0.0)
- OR logic: The double pipe || combines multiple ranges (e.g., ^1.0.0 || ^2.0.0)
- Tags: You can install a specific version tag, such as latest or beta.
  
## Best Practices 
- Use lock files: Always commit your package-lock.json (or yarn.lock) file to your version control system. This ensures that every developer and environment installs the exact same version of all dependencies, providing stability and reproducibility.
- Default to caret (^): The caret is the default when you run npm install --save and is generally recommended for libraries, as it allows consumers to deduplicate packages while still receiving compatible updates.
- Pin versions for applications: For applications that are not consumed by other packages, you may choose to pin all dependencies to exact versions for maximum predictability, relying on lock files to manage updates.

# Why commit `package-lock.json`

**Reproducible Builds** 
The `package.json` file specifies version ranges (e.g., ^1.2.3), meaning different team members or environments could install different patch or minor versions over time. The package-lock.json file, however, locks down the exact versions of all dependencies and their sub-dependencies, guaranteeing an identical node_modules tree every time npm install is run.

**CI/CD**
Use `npm ci` in automated environments: In continuous integration (CI) and deployment pipelines, use the npm ci command instead of npm install. The npm ci command specifically requires and uses the existing lock file, ensuring the exact same dependencies are installed and failing if the lock file and package.json are out of sync.