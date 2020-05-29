## Progress
- [ ] Website documentation command in ansible/ansible repo
    - [ ] 
- [ ] ansible-test build-website test
- [ ] Fix any ansibulled commands that were broken by these changes
- [ ] Build docs for devel (Possibly later PR)
    - [ ] Parse the deps from an ansibulled .in file
    - [ ] Download the latest versions of those collections
    - [ ] Git clone the latest version of ansible-base
- [ ] Build docs for a collection (Later PR)
    - [ ] ?
- [ ] Build docs for a single plugin (Later PR)
    - [ ] ?
- [ ] Write tests (Later PR)
- [ ] Documentaation of ansibulled itself (Later PR)

# Website builder
* Lives in ansible/ansible
* Plugin of hacking/build-ansible.py
* normally called from make webdocs, and other make targets

## Use cases
### Build the website
* Called by jenkins to build the website
* Builds collections and ansible-base documentation

1. User runs make webdocs
2. make webdocs invokes build-ansible.py
3. build-ansible.py runs antsibull-docs to extract rst from all of the files
4. build-ansible.py invokes sphinx
5. website is built.

### Called by developer to iterate over docs they are writing
* Developer writes some new content
* Invokes a make target to build that subset of docs

#### Legacy
1. User calls make webdocs MODULEARGS=ping
5. subset of the website is built consisting of the module and the static site.

1. User calls make webdocs
2. the Makefile calls plugin_formatter on 
#### New workflow
1. User writes new static site content
2. User calls make webstatic
3. Make runs build-ansible.py website --static-site
4. build-ansible.py builds just the staticsite

1. User changes the documentation in three plugins
2. User calls make webdocs MODULEARGS=foo,bar,baz
3. Make runs build-ansible.py website --module foo --module bar --module baz
4. build-ansible.py builds the rst for those
5. build-ansible.py builds the website along with just those.


### Called by ansible-test to test that the website is building correctly
* in CI, ansible-test runs to build the pieces of the website that are in ansible-base
* Use antsibull to extract the pieces from ansible-base plugins
* use website build to put the rest together.


# Antsibull-docs
## Inputs
* deps file (when we're going to document a stable ansible release list of collections without versions (when we're going to document devel)
* Single collection (when we're going to document a third party collection)
* path to collection or collection name (When we're going to document a third party collection or test a collection [might not work with fragments?)
* path to a single file (for testing) Should we warn on fragments?

## Outputs
*Always rst files*
* In a collection hierarchy:
** collections/community.general/FOOBAR_module.rst
** collections/community.general/index.rst
** @ Debatable: collections/index.rst; the proof of concept will include this
* A single collection:
** FOOBAR_module.rst
** index.rst
* A single file:
** FOOBAR_module.rst

## Responsibilities of other tools
* @ Debatable: construction of collections/index.rst; this will be in ansibulled-docs for the proof of concept
* turning the rst into a website (website builder in ansible-base will do this for us.  Third parties will use sphinx and link what we generate into an upper level index.rst) that give an overview)
* Generate a list of redirects.  This will need to parse routing.yml in ansible-base and collections and generate apache redirect from the ansible-base name to whatever the newest name is.  I'll write a different script for this
* Determining the collections to be used (This is done by ansibulled when it builds a collection)