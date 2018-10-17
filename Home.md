Main page for the Vagrant Repository project.

See the [[Architecture|Architecture]] page for details of the technical architecture of the Vagrant Repository.

The repository is for private hosting, versioning and management of Vagrant boxes.

The Vagrant Repository has a management user interface that allows users to manage Vagrant boxes in the repository.

Through the user interface the repository users can create managed boxed, create and modify new versions of the boxes, and upload box images to the repository box file store.

The Vagrant Repository also has an API that exposes REST-endpoints used by the GUI. It also exposes REST-endpoints used by Vagrant clients to read metadata about the hosted boxes in the repository.