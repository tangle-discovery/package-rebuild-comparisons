# npm prettier@3.10.3

- package: prettier
- version: 3.10.3
- source_ref: bd676aae6a3805672a21d02198e5d17c9cb1a97b
- repository: git+https://github.com/prettier/prettier.git
- rebuilt: yes
- identical: no
- file_level: na
- cause_class: published_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: declared build path (install + build + pack)
- one_command_rebuild: `git clone git+https://github.com/prettier/prettier.git; git checkout bd676aae6a3805672a21d02198e5d17c9cb1a97b; npm pack --ignore-scripts`
- diff_summary: Rebuild not completed: source_clone_failed. blocker recorded.
- evidence: published_sha256=ffa3b7561988ecf005bf73684c2a04364470f11c8c12834224bc8915d797467c; error=source_clone_failed
- recheck_hint: See recheck_hint in divergences.md
