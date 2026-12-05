# Python variant, generic web app.
# Pick this folder when the spec fits Python, for example a Flask or FastAPI style build.

# A slim, current image keeps the build fast and the attack surface low.
FROM python:3.13-slim

# All app files live in one predictable place inside the container.
WORKDIR /app

# Python runs cleaner in containers with these two settings.
# The first stops bytecode files cluttering the image. The second sends logs straight out.
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1

# Copy the requirements file first, on its own.
# Docker caches this layer, so installs only rerun when requirements change.
COPY requirements.txt ./

# Install exactly what the requirements file names.
RUN pip install --no-cache-dir -r requirements.txt

# Now copy the app source.
COPY . .

# The port the app listens on. The compose file maps this same port to the host.
EXPOSE 8000

# One start command, the same one a judge will trigger through docker compose up.
# Swap app.py for your real entry point on the day, and keep it this simple.
CMD ["python", "app.py"]
