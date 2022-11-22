Welcome to the file_socket_demo wiki!


    struct ucred cred;
    socklen_t ucred_len = sizeof(struct ucred);
    getsockopt(new_fd, SOL_SOCKET, SO_PEERCRED, &cred, &ucred_len);
    // printf("Credentials from SO_PEERCRED: pid=%d, uid=%d, gid=%d\n",
    //     cred.pid, cred.uid, cred.gid);
