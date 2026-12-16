FROM busybox:1.38.0@sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
ARG JOB_MESSAGE=backup
RUN echo "$JOB_MESSAGE" > /job-message
CMD ["sh", "-c", "cat /job-message; exit 0"]
