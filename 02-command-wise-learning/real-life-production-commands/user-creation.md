- User creation with history disable:
  ```bash
	# Disable history for this session
	set +o history

	# Create users without leaving password in history
	useradd NGD001100 -c "Md. Minhadul Islam, System Operation"
	echo "NGD001100:password" | chpasswd

	# Re-enable history
	set -o history
	```

- Reload sshd to update sshd_config
  ```bash
	vim /etc/ssh/sshd_config
	sshd -t
	systemctl reload sshd
	```


- User creation with comment

  ```bash
  useradd admin -c "admin user for Admin operation"
  ```